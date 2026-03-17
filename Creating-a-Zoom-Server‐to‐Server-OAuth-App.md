# Authentication Overview
Zoom must authenticate each HTTP request made to the Zoom API. Zoom supports [OAuth 2.0](https://tools.ietf.org/html/rfc6749) for authentication. This lets applications obtain access to Zoom resources, such as a user's profile information, using the Zoom API.

A **Server-to-Server OAuth app** enables you to securely integrate with Zoom APIs and get your account owner access token without user interaction. 

The instructions below explain how to create a Server-to-Server OAuth app, which credentials will be used by all Python scripts in this library.
<br><br>

# Creating a Zoom Server-to-Server OAuth App

## ⚙️ Step 1: Sign in to the Zoom App Marketplace
1. Go to **https://marketplace.zoom.us/**
2. Sign in with your **Zoom account** that has **developer permissions** (typically the account owner or admin).
<br><br>

## 🧩 Step 2: Create a Server-to-Server OAuth App
1. Click **Develop → Build App** (top-right corner).
2. Choose **Server-to-Server OAuth** and click **Create**.
3. Enter:
    - **App Name** (e.g., “Python Zoom API Integration”)
    - **Company Name** and **Developer Contact Info**
4. Click **Continue**.
<br><br>

## 🔐 Step 3: Configure App Credentials
1. Zoom automatically generates:
    - **Account ID**
    - **Client ID**
    - **Client Secret**
2. Copy these values — you’ll need them in your Python script.

    _(Keep them secure; treat them like passwords.)_
<br><br>

## 🧾 Step 4: Define Scopes (Permissions)
1. Go to the **Scopes** tab.
2. Click **Add Scopes** and select the API permissions your script needs.

    Examples:
    - **meeting:read:admin** – read meeting details
    - **user:read:admin** – list users
    - **phone:read:admin** – access phone data
3. Save your changes.
<br><br>

## 🚀 Step 5: Activate the App
1. Click **Activate your app**.
2. The app is now ready to generate access tokens for API calls.
