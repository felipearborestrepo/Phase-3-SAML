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

### Step 2: Add the SAML app and set the basic configuration

**Goal:** Register the app in Entra ID and tell Entra the app's identity and where to deliver assertions.

**What I did:**
1. Added the **Microsoft Entra SAML Toolkit** from the Entra gallery as **NovaLab SAML Toolkit**.
2. Chose SAML as the single sign-on method.
3. Set the Identifier, Reply URL and Sign on URL.
4. Confirmed the settings with the Azure CLI.

<img width="1146" height="713" alt="Screenshot 2026-12-03 at 15 28 05" src="https://github.com/user-attachments/assets/da00f7af-0691-460b-a75c-da1415236ade" />

<img width="773" height="623" alt="Screenshot 2026-12-03 at 15 27 47" src="https://github.com/user-attachments/assets/f65f087f-5683-4088-b67d-90bf7d74fc9f" />

<img width="832" height="623" alt="Screenshot 2026-12-03 at 15 26 55" src="https://github.com/user-attachments/assets/0ddf07ec-d567-4d57-b76c-092abcd69c25" />


**The app:** the SAML Toolkit is a test service provider published by Microsoft. It displays every claim it receives, which makes it ideal for learning and troubleshooting SAML.

**What adding a gallery app creates:**
- An **app registration**: the application's definition, where the Identifier and Reply URL are stored.
- A **service principal** (the Enterprise application): where single sign-on, user assignment and policies are configured.

**Basic SAML Configuration:**

| Field | Value | Role in the assertion |
|---|---|---|
| Identifier (Entity ID) | `https://samltoolkit.azurewebsites.net` | Becomes the `Audience`: the app rejects assertions addressed to anyone else |
| Reply URL (ACS) | `https://samltoolkit.azurewebsites.net/SAML/Consume` | The only address Entra will send assertions to |
| Sign on URL | `https://samltoolkit.azurewebsites.net/` | Where SP-initiated sign-in starts |

**Why the Reply URL matters for security:** Entra only delivers assertions to Reply URLs registered for the app. If an attacker could change where assertions go, they could capture a signed proof of someone's identity.

**This is half of the handshake:** Entra now knows the app. In Step 4, the app learns about Entra (its Login URL, Identifier and signing certificate).

**Key terms:**
- **Gallery app:** a template for a known application, with SSO defaults prepared by Microsoft.
- **Entity ID:** a unique name for an identity provider or service provider.
- **`preferredSingleSignOnMode`:** the service principal setting that records the SSO method (`saml`).

**Commands used (in order):**

1. *(Entra admin center: added the gallery app, chose SAML, and saved the Basic SAML Configuration.)* Confirm the service principal exists and uses SAML.
   ```bash
   az ad sp list --display-name "NovaLab SAML Toolkit" --query "[].{name:displayName, sso:preferredSingleSignOnMode, appId:appId}" -o table
   ```

2. Show the Identifier and Reply URL stored on the app registration.
   ```bash
   az ad app list --display-name "NovaLab SAML Toolkit" --query "[].{identifierUris:identifierUris, replyUrls:web.redirectUris}" -o json
   ```
<img width="914" height="257" alt="Screenshot 2026-12-03 at 15 28 35" src="https://github.com/user-attachments/assets/8a6ede83-5305-442c-b2a9-1bfef92b2eca" />

3. Save to GitHub.
   ```bash
   git add .
   git commit -m "Phase 3, Step 2: SAML app and basic configuration"
   git push
   ```

   <img width="849" height="521" alt="Screenshot 2026-12-03 at 15 43 11" src="https://github.com/user-attachments/assets/91459fc7-a7ab-496b-8da1-a01d77604d9f" />

### Step 3: Attributes & Claims

**Goal:** Decide what information Entra ID puts inside the SAML assertion.

**What I did:**
1. Reviewed the required NameID and the template's default claims.
2. Added a `department` claim from the user's department attribute.
3. Added a groups claim limited to the groups assigned to the application.

<img width="1364" height="883" alt="Screenshot 2026-12-03 at 22 38 19" src="https://github.com/user-attachments/assets/2ec05e43-f562-4267-9adb-ef36acf59aea" />


**The NameID (Unique User Identifier):**
The app uses the NameID to find the user's account. It must match what the app stores, exactly.

| Source | Pros | Risk |
|---|---|---|
| `user.userprincipalname` (used here) | Readable; often matches the app's username | A UPN change makes the app treat the user as someone new |
| `user.objectid` | Never changes | Not human-readable |

**The claims:**

| Claim | Source | Purpose |
|---|---|---|
| `.../claims/emailaddress` | `user.mail` | Email |
| `.../claims/givenname` | `user.givenname` | First name |
| `.../claims/surname` | `user.surname` | Last name |
| `.../claims/name` | `user.userprincipalname` | Username |
| `department` | `user.department` | Lets the app make decisions by department |
| groups | Group IDs, groups assigned to the app only | Lets the app authorize by group |

<img width="803" height="312" alt="Screenshot 2026-12-03 at 22 58 16" src="https://github.com/user-attachments/assets/7f4d359c-64ae-4244-b7bc-771ed8ac189a" />

<img width="1371" height="653" alt="Screenshot 2026-12-03 at 22 36 01" src="https://github.com/user-attachments/assets/367c39fa-a2a5-4007-b7b0-d34d36963809" />

The `http://schemas.xmlsoap.org/...` names are standard claim identifiers that apps recognize; they are names, not URLs that get called.

**Why only the groups assigned to the app:** users can belong to hundreds of groups. Sending all of them bloats the assertion, reveals the organization's group structure to the app, and can exceed Entra's group-claim limit. The app receives only what it needs.

<img width="1364" height="883" alt="Screenshot 2026-12-03 at 22 38 19" src="https://github.com/user-attachments/assets/c98eb6a3-49c2-4d86-8e2c-7cc485e042b5" />

**Compared with Phase 2:** the `groups` claim here plays the same role as `groups` in the HR API's access token: the app authorizes on group IDs, which never change, instead of names.

**Key terms:**
- **Claim:** a piece of information about the user inside the assertion.
- **NameID:** the claim the app uses to identify the user.
- **Source attribute:** the user property in Entra that fills a claim.
- **Namespace:** an optional prefix that makes a claim name globally unique.

<img width="856" height="275" alt="Screenshot 2026-12-03 at 22 46 15" src="https://github.com/user-attachments/assets/c5b524d0-f578-4a3d-83df-59213ffbe311" />
