# Sahubyte User

The customer side of an on-site repair service. A customer books a hardware or software repair, follows the visit and downloads the bill, all from one Flutter app.

It works together with the technician app, [sahubyte_vendor](https://github.com/ashish-kumar108/sahubyte_vendor). I built both at TechCanOpus Professus LLP.

## What a customer can do

1. Sign up and log in, or reset a password
2. Pick a service category, a brand and the problem
3. Describe the issue and attach files
4. Set the address on a map and choose a date and time
5. Track the booking, the assigned technician and the parts used
6. Read the job card and download invoices and receipts as PDF
7. Rate the finished job

## How the code is organised

```text
lib/
  data/         HTTP service and API exceptions
  model/        Typed request and response models
  repository/   Auth, profile, service catalog, enquiries
  view_model/   State for auth and profile
  view/         Screens and shared widgets
```

The app follows MVVM. Screens talk to view models and repositories, and only the repositories know the API.

## Tests

26 automated tests cover the request format sent to the API, parsing of its responses, and layout on a narrow phone.

```bash
flutter pub get
flutter test
```

## Built with

Flutter, Dart, REST APIs, flutter_map, geolocator, geocoding, file_picker, pdf, shared_preferences

The app needs its own backend for live data.


## About me

I'm Ashish Kumar, a Flutter developer. More work: [portfolio](https://ashish-kumar-flutter.vercel.app) | [GitHub profile](https://github.com/ashish-kumar108)
