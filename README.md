# .NET 10 JWT Authentication Demo (Minimal API + OpenAPI & Swagger)

A lightweight **.NET 10 Minimal API** demonstration showing how to implement **JWT Bearer Authentication** with **1-hour token expiration** and configure **OpenAPI / Swagger UI** to test protected endpoints directly in the browser.

---

## Project Structure

```text
├── src/
│   └── JWTDemo.Api/
│       ├── Program.cs
│       ├── appsettings.json
│       └── JWTDemo.Api.csproj
└── README.md
```

---

## Features

- **.NET 10 Minimal API** architecture with clean endpoint mapping
- **JWT Bearer Token Generation & Validation** (`Microsoft.AspNetCore.Authentication.JwtBearer`)
- **1-Hour Token Expiration** configured for generated access tokens
- **OpenAPI Security Scheme Integration** (`IOpenApiDocumentTransformer`) for Bearer authentication
- **Swagger UI Support** with an interactive **Authorize** button for testing secured endpoints

---

## Prerequisites

- **.NET 10 SDK** installed on your machine
- A code editor such as **Visual Studio 2022/2026**, **VS Code**, or **JetBrains Rider**

---

## Project Setup & Running Locally

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

### 2. Configure JWT Settings

Ensure `src/demo.api/appsettings.json` (or User Secrets) includes your JWT configuration values:

```json
{
  "Jwt": {
    "Key": "YourSuperSecretSigningKeyWithAtLeast32Characters",
    "Issuer": "JwtAuthDemo",
    "Audience": "JwtAuthDemoUsers"
  }
}
```

### 3. Restore Dependencies & Run

```bash
dotnet restore src/demo.api/demo.api.csproj
dotnet run --project src/demo.api/demo.api.csproj
```

Once running, open your browser and navigate to the Swagger UI endpoint (typically `https://localhost:<port>/swagger`).

---

## Testing Authentication in Swagger UI

1. **Generate a Token:**
   - Expand the **Login / Token** endpoint (e.g., `POST /login`) in Swagger UI.
   - Click **Try it out**, enter the demo credentials, and click **Execute**.
   - Copy the `token` value returned in the response body (valid for **1 hour**).

2. **Authorize Swagger UI:**
   - Click the **Authorize** button at the top right of the Swagger UI page.
   - Paste your JWT token into the input field (enter the raw token, or `Bearer <your-token>` depending on your security scheme setup) and click **Authorize**.

3. **Call Protected Endpoints:**
   - Expand any protected endpoint (decorated with `.RequireAuthorization()`).
   - Click **Try it out** and **Execute** to verify a `200 OK` response.
   - Calling the same endpoint without authorizing—or after the **1-hour** expiration—will return `401 Unauthorized`.

---

## Key Concepts Covered

- Registering authentication and authorization middleware (`AddAuthentication`, `AddJwtBearer`, `AddAuthorization`)
- Generating signed `JwtSecurityToken` instances with a `60-minute` lifetime (`DateTime.UtcNow.AddHours(1)`)
- Extending `.NET 10` built-in OpenAPI generation (`AddOpenApi`) to include the Bearer security definition and requirement
- Serving the OpenAPI document through **Swagger UI** for interactive API testing

---

## License

This project is open-source and available under the **MIT License**.
