# Phase 3: SAML 2.0 Single Sign-On with Microsoft Entra ID

Part of my **Identity Platform as Code** project for the fictional company **NovaLab**.
- **Phase 1:** users and groups automated in Entra ID and Okta with Terraform
- **Phase 2:** OIDC sign-in and OAuth 2.0 API protection
- **Phase 3 (this repo):** SAML 2.0 single sign-on, with Entra ID as the identity provider

## Steps

### Step 1: SAML concepts, repository and tools

**Goal:** Understand how SAML works before configuring it, and prepare the tools to see it working.

**What I did:**
1. Studied the SAML flow and the settings both sides must agree on.
2. Created this repository.
3. Installed **SAML-tracer**, a browser extension that captures SAML messages, and allowed it in private windows.

**Why SAML exists:**
Without single sign-on, every app has its own password, and removing a leaver means remembering every app. With SAML, apps trust Entra ID to say who the user is: one sign-in for the user, one place to remove access for IT.

**The roles:**

| Role | In this project | Job |
|---|---|---|
| **Identity provider (IdP)** | Microsoft Entra ID | Signs the user in and issues a signed assertion |
| **Service provider (SP)** | The app | Trusts the IdP's signature and lets the user in |

**The flow:**

```
1. The user opens the app (SP-initiated only)
2. The app redirects the browser to Entra (SP-initiated only)
3. The user signs in to Entra (password, MFA, Conditional Access)
4. Entra checks the user is assigned to the app
5. Entra builds an XML assertion and signs it with its private key
6. The browser POSTs the assertion to the app's Reply URL (ACS)
7. The app verifies the signature, issuer, audience and validity window
```

**The settings both sides must agree on:**

| Setting | Meaning | Stored in |
|---|---|---|
| Identifier (Entity ID) | The app's unique name | Entra and the app |
| Reply URL (ACS) | Where assertions are delivered | Entra and the app |
| Entra Identifier (Issuer) | Entra's unique name | The app |
| Login URL | Where the app sends users to sign in | The app |
| Signing certificate | Entra's public key, to verify signatures | The app |

Most SAML failures are one of these values not matching.

**SAML vs OIDC (Phase 2):**

| | SAML 2.0 | OIDC |
|---|---|---|
| Token | XML assertion | JSON Web Token |
| Issuer / audience | `Issuer` / `Audience` | `iss` / `aud` |
| User | `NameID` | `sub` / `oid` |
| Expiry | `NotOnOrAfter` | `exp` |
| Typical use | Enterprise SaaS | Modern web and mobile apps |

**Key terms:**
- **Assertion:** the signed XML statement about the user.
- **IdP-initiated:** sign-in starts at the identity provider (My Apps).
- **SP-initiated:** sign-in starts at the app.
- **ACS (Assertion Consumer Service):** the app endpoint that receives assertions.
- **SAML-tracer:** a browser extension that captures and decodes SAML messages.

**Commands used (in order):**

1. Create the project folder, make it a Git repository with `main` as the first branch, and add a folder for screenshots.
   ```bash
   cd ~/Desktop
   mkdir Phase-3-SAML
   cd Phase-3-SAML
   git init -b main
   mkdir images
   ```

2. *(VS Code: created `.gitignore` and `README.md`.)* Save the first commit.
   ```bash
   git add .
   git commit -m "Phase 3, Step 1: Repository and SAML concepts"
   ```

3. Create the repository on GitHub, link it, and upload the commit.
   ```bash
   gh repo create Phase-3-SAML --public --source=. --remote=origin --push
   ```

   <img width="882" height="426" alt="Screenshot 2026-12-02 at 18 17 53" src="https://github.com/user-attachments/assets/2dbc4b96-1531-4879-a132-c96777530af0" />


4. *(Browser: installed SAML-tracer and allowed it in private windows.)*
