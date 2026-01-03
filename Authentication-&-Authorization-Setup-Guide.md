This document is the single source of truth for authentication and authorization
in the AI Decision Council application.

============================================================

OVERVIEW

The application supports:
- Microsoft Entra ID (Azure AD) – Work / School accounts
- Microsoft Account – Personal Microsoft accounts
- Google – Personal Google accounts
- File-based approved user authorization with hot reload
- Detailed authentication and authorization debug logging
- Optional authentication bypass for local development only

IMPORTANT SECURITY NOTES
- Never commit secrets to source control
- Never store secrets in appsettings.json
- Use .NET User Secrets for local development
- Use Azure App Service Application Settings or environment variables for production

============================================================

QUICK START

LOCAL DEVELOPMENT AUTH BYPASS (OPTIONAL)

For early local development, authentication can be temporarily disabled.

In appsettings.json:
Authentication.Enabled = false

This allows access using an interim identity.

WARNING:
This MUST be set back to true before any production deployment.

============================================================

REQUIRED NUGET PACKAGES

Microsoft.AspNetCore.Authentication.OpenIdConnect
Microsoft.AspNetCore.Authentication.Google
Microsoft.AspNetCore.Authentication.MicrosoftAccount
Microsoft.Identity.Web

============================================================

APPROVED USERS CONFIGURATION

File location:
DXO/approved-users.json

Example:
{
  "approvedUsers": [
    "user1@example.com",
    "user2@company.com"
  ]
}

Wildcard access (development only):
{
  "approvedUsers": ["*"]
}

Behavior:
- Hot reload enabled (no app restart required)
- Email comparison is case-insensitive
- Empty list denies all access
- "*" grants access to all authenticated users

============================================================

PROVIDER REGISTRATION

MICROSOFT ENTRA ID (AZURE AD)
- Azure Portal → Azure Active Directory → App Registrations
- Redirect URI:
  https://your-domain.com/signin-oidc

MICROSOFT ACCOUNT
- Azure Portal → App Registrations
- Redirect URI:
  https://your-domain.com/signin-microsoft

GOOGLE
- Google Cloud Console → APIs & Services → Credentials
- Redirect URI:
  https://your-domain.com/signin-google

============================================================

CONFIGURATION RULES

- appsettings.json contains NON-SECRET configuration only
- Secrets must NEVER be stored in appsettings.json
- Secrets are loaded from:
  - User Secrets (local development)
  - Azure App Service Application Settings / Environment Variables (production)

============================================================

LOCAL DEVELOPMENT (USER SECRETS)

Set secrets using:

dotnet user-secrets set "Authentication:EntraId:ClientSecret" "SECRET"
dotnet user-secrets set "Authentication:MicrosoftAccount:ClientSecret" "SECRET"
dotnet user-secrets set "Authentication:Google:ClientSecret" "SECRET"

Verify:
dotnet user-secrets list --project DXO/DXO.csproj

============================================================

PRODUCTION (AZURE APP SERVICE)

Application Settings keys:

Authentication__EntraId__ClientSecret
Authentication__MicrosoftAccount__ClientSecret
Authentication__Google__ClientSecret

Notes:
- Use double underscores
- Save settings and restart the App Service

============================================================

TESTING

Start the app:
dotnet run

Validate:
- Successful login with each provider
- User email appears in UI
- Authorization respects approved-users.json

Monitor logs for:
[AUTH-DEBUG]

============================================================

TROUBLESHOOTING

NO EMAIL CLAIM FOUND
- Ensure provider includes email scope
- Verify consent configuration

NOT IN APPROVED LIST
- Check approved-users.json
- Verify normalized email in logs
- Use wildcard temporarily for validation

REDIRECT URI MISMATCH
- Ensure exact match (scheme, port, trailing slash)

PROVIDER NOT CONFIGURED
- Missing ClientId or ClientSecret
- Wrong environment
- Misnamed environment variables

============================================================

SECURITY BEST PRACTICES

- Enforce HTTPS in production
- Rotate secrets regularly
- Keep approved user list minimal
- Audit access periodically
- Disable wildcard access in production
- Never deploy with Authentication.Enabled = false

============================================================
