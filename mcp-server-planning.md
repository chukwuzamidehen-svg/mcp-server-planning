# Planning an MCP Server for a RESTful Application

**Author:** Chukwuzam Idehen  
**Course:** INFO-U762 — Interoperability  
**Module:** 7  
**Date:** December 8, 2026

## A. Underlying API Selection

For this project, I will extend the RESTful API planned in Module 4 using the National Highway Traffic Safety Administration (NHTSA) Vehicle Product Information Catalog (vPIC) API. The public API provides vehicle information, including manufacturers, models, model years and vehicle identification number (VIN) decoding. This is useful for an AI model because a user can request vehicle information in natural language without needing to understand the structure of an HTTP request.

The public API will remain a read-only source. My Flask REST API will retrieve information from NHTSA and maintain a separate SQLite database of saved vehicle records. This allows the application to support all four CRUD operations without attempting to modify NHTSA's data.

### Public API endpoints

Base URL: `https://vpic.nhtsa.dot.gov/api/vehicles`

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/GetMakesForVehicleType/car?format=json` | Retrieve car manufacturers. |
| GET | `/GetModelsForMakeYear/make/{make}/modelyear/{year}?format=json` | Retrieve models for a manufacturer and model year. |
| GET | `/DecodeVinValues/{vin}?format=json` | Decode a vehicle identification number. |

### Extended REST API contract

The application will use `/api/v1` as its versioned base path. Individual saved records are identified by a unique integer ID. Public lookup resources are identified by their make, year or VIN. The API is stateless because every request contains the parameters and authorization needed to process it independently. Persistent database records represent application state, not conversational or client session state.

| Method | Endpoint | Purpose | Success | Possible errors |
|---|---|---|---|---|
| GET | `/api/v1/makes` | Retrieve car makes from NHTSA | 200 | 502, 503, 504 |
| GET | `/api/v1/models?make=Honda&year=2022` | Retrieve models from NHTSA | 200 | 400, 502, 503, 504 |
| GET | `/api/v1/vin/{vin}` | Decode a VIN using NHTSA | 200 | 400, 422, 502, 503, 504 |
| GET | `/api/v1/vehicles` | List authorized saved vehicles | 200 | 401, 403, 500 |
| GET | `/api/v1/vehicles/{id}` | Retrieve a saved vehicle | 200 | 401, 403, 404, 500 |
| POST | `/api/v1/vehicles` | Create a saved vehicle | 201 | 400, 401, 403, 409, 422, 500 |
| PUT | `/api/v1/vehicles/{id}` | Replace an existing saved vehicle record | 200 | 400, 401, 403, 404, 409, 422, 500 |
| DELETE | `/api/v1/vehicles/{id}` | Delete a saved vehicle | 204 | 401, 403, 404, 500 |

Requests containing a body will use `Content-Type: application/json`. Successful creation will include a Location header identifying the new record. The PUT operation replaces the writable fields rather than performing a partial update. Repeating a PUT or DELETE has the same intended effect on resource state.

A saved vehicle will have the fields `id` (server-generated integer), `vin` (17-character string, unique per owner), `make` (string), `model` (string), `year` (integer), and `notes` (string, maximum 500 characters). Ownership and timestamps are maintained by the server. For POST and PUT, the client provides VIN and notes; the REST API verifies the VIN and derives make, model and year from NHTSA. A failed lookup does not create or replace a record.

Example POST request:

```json
{"vin":"1HGCM82633A004352","notes":"Vehicle being considered for purchase"}
```

Illustrative successful response (values are examples, not a live lookup):

```json
{"id":1,"vin":"1HGCM82633A004352","make":"HONDA","model":"Accord","year":2003,"notes":"Vehicle being considered for purchase"}
```

Errors will use a consistent JSON structure, such as `{"error":{"code":"VEHICLE_NOT_FOUND","message":"No accessible vehicle was found with that ID."}}`. Unexpected upstream responses will be treated as gateway errors rather than presented as valid vehicle data.

## B. MCP Capability Mapping

The MCP server will act as the bridge between the AI client and my Flask REST API. Python decorators register functions with the MCP server and associate them with semantic capabilities. Instead of asking the AI to construct HTTP requests, the server will expose named tools, resources and prompts.

### Tools — `@mcp.tool()`

| Tool | Input schema | Return type | REST mapping |
|---|---|---|---|
| `get_makes` | None | List of make objects | GET `/makes` |
| `get_models` | `make: str`, `year: int` | List of model objects | GET `/models` |
| `decode_vin` | `vin: str` | Vehicle information object | GET `/vin/{vin}` |
| `list_vehicles` | None | List of saved vehicle objects | GET `/vehicles` |
| `get_vehicle` | `vehicle_id: int` | Saved vehicle object | GET `/vehicles/{id}` |
| `save_vehicle` | `vin: str`, `notes: str = ""` | Created vehicle object | POST `/vehicles` |
| `update_vehicle` | `vehicle_id: int`, `vin: str`, `notes: str = ""` | Updated vehicle object | PUT `/vehicles/{id}` |
| `delete_vehicle` | `vehicle_id: int` | Confirmation object | DELETE `/vehicles/{id}` |

Paths in this table are relative to `/api/v1`. Write tools require authorization and separate user approval before execution. The delete tool converts the REST API's empty 204 response into a confirmation object, for example `{"deleted":true,"id":1}`.

### Resources — `@mcp.resource()`

Resources expose read-only information using descriptive URIs rather than allowing arbitrary URL access.

| URI or URI template | REST mapping | Purpose |
|---|---|---|
| `vehicle://makes` | GET `/api/v1/makes` | Reference list of manufacturers |
| `vehicle://models/{make}/{year}` | GET `/api/v1/models?make={make}&year={year}` | Model reference data for a specific make and year |
| `vehicle://api/schema` | GET `/api/v1/schema` | Read-only JSON documentation describing fields and validation rules |

The `/api/v1/schema` endpoint will be an additional GET-only documentation endpoint returning HTTP 200. The server may cache public manufacturer lists for a short period, such as 15 minutes, to reduce unnecessary external requests. Cached data will have an expiration time and will not contain private vehicle records. Dynamic resources will validate their URI parameters and retrieve the requested fragment through the REST API.

### Prompts — `@mcp.prompt()`

| Prompt | Arguments | Purpose |
|---|---|---|
| `vehicle_lookup` | Optional make and year | Guide the conversation toward identifying vehicle models and collecting missing parameters. |
| `vin_lookup` | Optional VIN | Ask for a VIN, explain its required format and guide the model toward decoding it. |
| `manage_saved_vehicle` | Optional action and vehicle ID | Clarify whether the user wants to create, retrieve, update or delete a saved record and request missing information. |

Prompts return instructions or messages, not database results. They help the model choose the correct tool but do not execute tools themselves.

### MCP protocol and transport

The MCP client and server will exchange JSON-RPC 2.0 messages. JSON-RPC defines the request, response and error format, while the transport defines how those messages are delivered. For the initial local implementation I will use standard input/output (stdio). The MCP host will launch the server as a subprocess and communicate through its standard input and output streams. Diagnostic logs will go to standard error so they do not interfere with protocol messages.

During initialization the client and server negotiate protocol capabilities. The client can discover tools using `tools/list`, invoke them using `tools/call`, discover resources using `resources/list` and `resources/templates/list`, read them using `resources/read`, and retrieve prompt templates using `prompts/list` and `prompts/get`. Resource templates allow the client to identify a specific fragment of data without needing to know the underlying HTTP URL.

## C. Interaction Data Flow

1. A user asks the LLM, for example, "What Honda models were available in 2022?"
2. The host uses its MCP client to discover the server's capabilities. The model selects `get_models` and extracts `make=Honda` and `year=2022`.
3. The MCP client sends a JSON-RPC tool request to the MCP server over stdio.
4. The MCP SDK validates the protocol message and tool arguments against the registered schema. The tool also applies business validation before sending an HTTP request.
5. The MCP server uses `httpx.AsyncClient` to send an asynchronous GET request to the Flask REST API.
6. The Flask API validates the request again and calls the appropriate NHTSA endpoint. For saved-record operations, the Flask API accesses SQLite and applies authorization checks.
7. NHTSA returns JSON to Flask. Flask checks the upstream response, extracts relevant fields from the `Results` array and returns a consistent JSON response.
8. The MCP server converts the response into a structured tool result. The MCP client delivers it to the host, and the LLM summarizes the results for the user.

Example JSON-RPC request:

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_models","arguments":{"make":"Honda","year":2022}}}
```

### Planned decorator implementation

The following Python snippet illustrates how the MCP tool will define its description, parameter schema and asynchronous HTTP request. It is illustrative code for the planning stage, not a tested implementation.

```python
from typing import Annotated
import httpx
from pydantic import Field
from mcp.server.fastmcp import FastMCP
from mcp.server.fastmcp.exceptions import ToolError

mcp = FastMCP("Vehicle Information Server")
BASE_URL = "http://127.0.0.1:5000/api/v1"

@mcp.tool()
async def get_models(
    make: Annotated[str, Field(min_length=1, max_length=80)],
    year: Annotated[int, Field(ge=1981, le=2027, strict=True)]
) -> list[dict]:
    """Retrieve vehicle models for a specified manufacturer and model year."""
    make = make.strip()
    if not make:
        raise ToolError("Enter a valid vehicle manufacturer.")
    try:
        async with httpx.AsyncClient(timeout=10.0) as client:
            response = await client.get(
                f"{BASE_URL}/models",
                params={"make": make, "year": year}
            )
            response.raise_for_status()
            result = response.json()
            if not isinstance(result, dict) or not isinstance(result.get("models"), list):
                raise ToolError("The vehicle service returned an unexpected response.")
            return result["models"]
    except httpx.TimeoutException:
        raise ToolError("The vehicle service timed out. Please try again.")
    except httpx.HTTPStatusError as exc:
        status = exc.response.status_code
        if status >= 500:
            raise ToolError("The vehicle service is temporarily unavailable. Please try again later.")
        raise ToolError(f"The vehicle lookup failed (HTTP {status}). Check the requested information.")
    except httpx.RequestError:
        raise ToolError("Unable to connect to the vehicle service.")
    except ValueError:
        raise ToolError("The vehicle service returned invalid JSON.")

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

The decorator registers the tool, the docstring provides its description, and Python annotations and Pydantic constraints define its input schema. The asynchronous call allows the server to wait for the REST response without blocking other asynchronous operations. The Flask endpoint will use its own HTTP client to communicate with NHTSA, using a fixed upstream base URL and encoded parameters. In the complete implementation, the year limit will be calculated dynamically as the current year plus one.

### Response mapping and error handling

The REST API will normalize NHTSA's `Results` array into an application response such as `{"models":[{"make":"HONDA","model":"Civic"}]}`. The tool extracts the models list and the MCP SDK serializes it into an MCP tool result, including text content and structured content when supported by the negotiated protocol and SDK. The model does not receive an unprocessed HTTP response.

Invalid JSON-RPC messages are handled as protocol errors. Valid tool calls that fail business validation or encounter HTTP failures are reported as tool execution errors with `isError: true` and readable text. If the Flask API returns HTTP 500, the MCP server returns a message explaining that the vehicle service is temporarily unavailable. Internal stack traces, credentials and database details are not exposed. An HTTP 200 from NHTSA is not automatically considered a successful VIN decode: the API must also inspect the returned error fields and required data.

Every tool execution will be independent. It will not assume that a make, VIN or vehicle ID supplied in a previous request is still available. The client must provide the required arguments each time. Database records and expiring public-data caches can persist without introducing conversational state into the tools.

## D. Prompt Context and Parameter Extraction

Unlike a traditional web form, the LLM interface collects information through conversation. If the user asks to find Honda models without specifying a year, the `vehicle_lookup` prompt will instruct the model to ask for the missing year before calling `get_models`. For a VIN lookup, the model will request the VIN if it has not been supplied. For saved vehicle operations, the model will identify the requested action and gather the required record ID, VIN and notes.

Example prompt definition:

```python
@mcp.prompt()
def vehicle_lookup(make: str = "", year: str = "") -> str:
    return (
        f"The user supplied make={make!r} and year={year!r}. "
        "Ask for any missing information. Once the manufacturer "
        "and model year are valid, use get_models to retrieve data. "
        "Do not invent missing parameters or execute write operations."
    )
```

Example read-only resource definition:

```python
import json

@mcp.resource("vehicle://models/{make}/{year}")
async def model_reference(make: str, year: str) -> str:
    if not year.isdigit() or not 1981 <= int(year) <= 2027:
        raise ValueError("Provide a supported four-digit model year.")
    return json.dumps(await get_models(make, int(year)))
```

Tool validation will enforce positive integer record IDs, nonempty manufacturer names, supported model years, a 17-character VIN using permitted VIN characters (excluding I, O and Q), and a maximum notes length of 500 characters. VINs will be normalized to uppercase. The server will reject unexpected fields and invalid data types. Missing or malformed arguments will produce a useful correction message instead of sending an invalid downstream request. Validation will be repeated in the Flask API because other clients may access it directly.

### Resource safety and separation of concerns

Prompts only provide conversational guidance. Resources only perform read operations. Tools handle actual GET, POST, PUT and DELETE operations. A prompt cannot authorize a write simply by instructing the model to perform one.

The local server will bind to the user's host through stdio, and Flask will initially listen only on the loopback interface. Saved-record endpoints will require a scoped bearer credential supplied through server configuration, not through model-generated tool arguments. Ownership checks will restrict access to the authenticated user's records. Read and write permissions will be separated.

For a state-changing action, the host must display the exact proposed action and target to the user. A trusted approval mechanism outside the LLM will issue a short-lived, single-use authorization bound to the operation and its arguments. The server will verify this authorization before forwarding the write request, and the REST API will enforce write authorization independently. A model-supplied Boolean such as `confirmed=true` will not be considered sufficient authorization. If trusted approval is unavailable, write tools will fail closed. Deletion will be limited to individual authorized records; arbitrary SQL and bulk deletion will not be exposed.

All database queries will use SQLAlchemy parameterization. Outbound requests will use fixed, approved API hosts. Credentials will be stored in environment variables and excluded from GitHub. Audit logs will record operation, authenticated identity, record ID, timestamp and outcome without storing credentials or unnecessarily exposing VINs. Public API data will be treated as data rather than instructions, and the model will not be allowed to bypass validation based on text returned by an external service.

## E. Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.12 | Primary development language |
| uv and `.venv` | Dependency management and isolated environment |
| MCP Python SDK (`mcp`) and its FastMCP interface | MCP server, decorators and protocol handling |
| Flask | Versioned REST API framework |
| httpx | Asynchronous MCP-to-REST requests and upstream HTTP calls |
| Pydantic | Input schemas and validation |
| SQLAlchemy and SQLite | Local persistence and CRUD operations |
| pytest and pytest-asyncio | REST and MCP integration testing |
| MCP Inspector | Interactive capability discovery and tool testing |
| Git and GitHub | Version control and public planning documentation |

## F. Implementation Steps

### 1. Project setup

Create a new GitHub repository named `mcp-server-planning`. Add this planning document, then establish an isolated Python environment for the future implementation. On Windows PowerShell, the planned setup commands are:

```powershell
uv init --python 3.12
uv add mcp flask httpx pydantic sqlalchemy
uv add --dev pytest pytest-asyncio
```

Use a `.gitignore` to exclude `.venv`, `.env`, database files and Python caches. Commit an `.env.example` containing placeholder configuration values, never real credentials.

### 2. Extend the Flask REST API

Implement the versioned public lookup endpoints and normalize NHTSA responses. Create the SQLite vehicle model and implement GET, POST, PUT and DELETE for saved records. Add validation, authentication, authorization and consistent HTTP status codes. Verify CRUD operations independently before connecting MCP.

### 3. Implement the MCP tools

Register the retrieval tools using `@mcp.tool()` and connect them to Flask with asynchronous HTTP requests. Add the saved-record write tools after implementing trusted approval and authorization. Map REST errors into readable MCP tool errors and define timeouts for external requests.

### 4. Define resources

Register the manufacturer list, model lookup URI template and API schema resource using `@mcp.resource()`. Confirm that each resource only performs GET requests. Implement expiration for any cached public reference data.

### 5. Create prompt templates

Register the vehicle lookup, VIN lookup and saved vehicle management prompts using `@mcp.prompt()`. Test whether the prompts guide the model toward requesting missing parameters instead of making assumptions.

### 6. Integration and security testing

Use the Flask test client, mocked HTTP responses, pytest and an MCP test client or Inspector. Run the following planned tests:

| Test | Expected result |
|---|---|
| Discover tools, resources and prompts | Registered capabilities and input schemas are visible. |
| Valid make and year | Normalized list of matching vehicle models. |
| Missing make or invalid year | Validation error; no downstream HTTP call. |
| Invalid VIN | Clear correction message; no database change. |
| Create, retrieve, replace and delete a test record | HTTP 201, 200, 200 and 204 respectively. |
| Duplicate VIN for the same owner | HTTP 409; no duplicate record. |
| Retrieve nonexistent record | HTTP 404 and readable MCP error. |
| Read resource | Data returned without changing the database. |
| Unapproved write or deletion | Request denied and database unchanged. |
| Attempt to access another user's record | Access denied or record not found. |
| Upstream 500, timeout or malformed JSON | Readable error; no fabricated result or incomplete database update. |
| Two unrelated consecutive tool calls | Each uses its own arguments without retaining prior conversational context. |

### 7. Final review and deployment

Document the final API contract, tool schemas, resource URIs, prompt arguments, environment settings and test results. Start the Flask service locally and configure the MCP-compatible host to launch the MCP server using stdio. A proposed host configuration will launch `uv run python mcp_server.py` from the project directory. Keep the REST API bound to localhost during initial deployment. If remote access is required later, evaluate Streamable HTTP with TLS, authentication and appropriate access controls rather than exposing the local development service directly.

The final repository will contain the planning document and, when implementation is undertaken, the server source, REST API source, dependency lockfile and tests. The current Module 7 submission is the planning document; implementation and testing described here are proposed work, not completed results.

## References

- National Highway Traffic Safety Administration. Vehicle Product Information Catalog (vPIC) API. https://vpic.nhtsa.dot.gov/api/
- Model Context Protocol. Protocol documentation. https://modelcontextprotocol.io/
- Model Context Protocol. Python SDK. https://github.com/modelcontextprotocol/python-sdk
- HTTPX. Documentation. https://www.python-httpx.org/
