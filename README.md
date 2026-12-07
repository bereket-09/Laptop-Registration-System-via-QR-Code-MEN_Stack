# Laptop Registration System with QR Codes (Node.js, Express, MongoDB)

**A web app for registering students' and staff members' laptops on a campus or in an office. Each laptop is stored with its owner's details and serial number, gets a QR code, and can be looked up later by scanning that QR code with a webcam or phone camera.**

| Registered laptops | Scan a QR code |
|---|---|
| ![List of registered laptops with owner, user type, serial number, model and colour](docs/screenshots/list.png) | ![QR scanner page with camera reader and serial number search](docs/screenshots/search.png) |
| **QR code generated for a new entry** | **Owner and laptop found by serial number** |
| ![QR code generated after registering a laptop, with owner name and serial number](docs/screenshots/generate.png) | ![Lookup result showing owner, serial number, model, department, year and colour](docs/screenshots/lookup.png) |

> All names, ID numbers, phone numbers and serial numbers in the screenshots are made-up sample data in a local MongoDB.

## Features

- **Register a laptop** with the owner's full name, ID number, user type (student, staff, other), department, year, phone number, laptop model, serial number and colour. Serial numbers are unique.
- **QR code per laptop**: after saving, the app generates a QR code from the serial number (`qrcode`) for printing or sticking on the device.
- **Scan to verify**: the search page uses the camera (`html5-qrcode`) or an uploaded image to read a QR code, then shows the registered owner and laptop details. You can also type a serial number.
- **List, edit and delete** registered laptops, and attach an owner photo (stored in `Images/` with Multer).
- **Login** through Auth0 (`express-openid-connect`); adding new entries requires a signed-in user.
- Material Dashboard UI rendered server-side with EJS.

## Tech stack

Node.js, Express, MongoDB with Mongoose, EJS templates, Material Dashboard (Bootstrap 5), `qrcode` for generation, `html5-qrcode` for scanning, Multer for photo upload and Auth0 via `express-openid-connect`.

## Run it locally

You need Node.js and a MongoDB database. A throwaway local one works:

```bash
docker run -d --rm --name laptop-mongo -p 27017:27017 mongo:7
```

Then:

```bash
npm install
export MONGODB_URI=mongodb://localhost:27017/laptop-registration   # see .env.example
node src/index.js            # or: npm run dev (nodemon)
```

Open http://localhost:3000. The app's settings are listed in [`.env.example`](.env.example). For login, set up your own Auth0 application and put its `clientID`, `issuerBaseURL` and a random `secret` in the `config` object in `src/index.js`. Never commit real connection strings or secrets.

## Project layout

```
src/index.js                  Express app: Auth0 setup, routes, QR generation, photo upload
src/controllers/controller.js list, create (with QR code), view and update laptops
src/models/model.js           Laptop schema (owner details, model, serialNumber, colour, photo)
src/db/db.js                  MongoDB connection
views/                        EJS pages: dashboard, list, add-new, generate, home (QR scan), viewSingle, update_pc
assets/                       Material Dashboard CSS/JS and the html5-qrcode scanner
Images/                       uploaded owner photos
```
