> 2024-11-29

## 1. Go to Google Cloud console
https://console.cloud.google.com
> `Sign in` or `Sign up` account.
> You may need to set up a billing account beforehand. 

## 2. Create a new `project` or an existing one
![cd1](https://github.com/user-attachments/assets/d288a587-3414-4bf8-b58f-6ef16082d65e)

![cd2](https://github.com/user-attachments/assets/d108170e-b244-471e-a52d-bed7afddbaf6)

![image](https://github.com/user-attachments/assets/9cc42721-0cf2-41ee-9c67-20e146469771)


## 3. Create credentials

![cd3](https://github.com/user-attachments/assets/bdf2ab76-ecb2-4b35-b44f-ef6268bd5594)

> You may need to set up the OAuth Consent screen before. (See [4. Setup OAuth Consent Screen](#4-setup-oauth-consent-screen))

![image](https://github.com/user-attachments/assets/d8cce85a-6298-486b-a763-f257b160ce4f)

![cd9](https://github.com/user-attachments/assets/d47ef9b4-6942-408e-903c-6611b75d49be)

> You don't have to download `JSON` file. You will need only `ClientId` and `ClientSecret`.

> Open `.env` file then fill the properties;


![cd10](https://github.com/user-attachments/assets/34c36d95-eb7b-4d26-86a3-d00e04f2cbc8)

> Save the `.env` file, then Jump to [5. Authentification](#5-authentification)


## 4. Setup OAuth Consent Screen (If you need it)
### a. Step 1
![cd4](https://github.com/user-attachments/assets/9f8bfa9a-723f-456f-b0bc-59c62ad4b447)

### b. Step 2
> For `Scope`, you don't have to do anything.
> But for `Test Users`, you have to register a user account (Who has Google calendars)

![cd8](https://github.com/user-attachments/assets/ddac8651-6570-47be-963c-afcee42d0d0d)

> Now you can return to [3. Create credentials](#3-create-credentials)


## 5. Authentification
> In the shell, execute the `google_auth.js`. It might have some `deprecation warning,` but ignore it. (no harm)

![image](https://github.com/user-attachments/assets/27accba3-8141-4c93-96e9-e6b713b7a2a6)

> This will open a browser. Continue to allow the permission that this module needs.

![image](https://github.com/user-attachments/assets/7228423a-5468-4352-8dc7-852c949ec1b4)

![image](https://github.com/user-attachments/assets/65599e6a-b80a-400d-bf4c-2180094008e8)
> It's OK. Don't worry about this. This means your app is just `test` mode, not publicly published. (And you don't want it.)
> Continue on.

![image](https://github.com/user-attachments/assets/b10656a7-9319-4024-b25c-c4c9caca03b4)
> Select All permission then continue.
> You will get a `refresh token`.

![cd6](https://github.com/user-attachments/assets/08b5ca1c-8633-4631-b186-ccabe2fa3a8c)


## 6. Setup `.env` again
> Open and fill `refreshToken` FIELD.

![cd7](https://github.com/user-attachments/assets/87ce57e4-6716-46ab-979a-c6876142484a)


## 7. Configuration
![image](https://github.com/user-attachments/assets/aa9bdd1a-b19a-4853-87a2-765161dbe62f)


## 8. Finish!
<img width="292" alt="image" src="https://github.com/user-attachments/assets/edcf06dd-9133-4409-b877-dd8ae0f02491">
