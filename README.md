![QtyaDoki](./src/logo.svg)

**QtyaDoki** is an app that connects pet owners and veterinarians. It was inspired by EESZT, Hungary's national e-health system, and brings the same idea to animal care: health records, treatments and appointments in one place.

This repository contains the **Android app for pet owners**. The app's interface is in Hungarian.

## Features

- Register and log in
- Manage your profile and pets, with photos from the camera or gallery
- View each pet's treatments and vaccinations
- Transfer a pet to another owner, who can accept or reject it
- Book vet appointments from the available time slots
- See appointment details, with the location on a map

## Built with

- **Kotlin** and **Jetpack Compose** (Material 3)
- **MVVM** architecture
- **Retrofit** for the REST API, with token-based authentication
- **Google Maps** for appointment locations
- **Glide** for image loading

## Screenshots

### Login and registration

The logo has a small tail-wagging animation.

![Login screen](./src/img1.png) ![Registration screen](./src/img2.png)

### Menu and profile

![Navigation menu](./src/img3.png) ![Profile](./src/img4.png) ![Profile editing](./src/img5.png)

### Pets

The list shows your pets, including transfers waiting to be accepted.

![Pet list](./src/img6.png) ![Pet details](./src/img7.png)

### Appointments

![Appointment list](./src/img8.png) ![Appointment details](./src/img9.png)
