## Overview

This repository contains **Cozy Coffee**, an Android coffee shop catalog and ordering application built in Kotlin. Following an MVVM-inspired architecture with `ViewBinding` and `LiveData`, the app fetches categories, promotional banners, and drink items from Firebase Realtime Database and lets users browse menus, inspect product details, and manage a shopping cart.

## Key Features & Architecture

- **MVVM & Repository Pattern:** Separates data access in `MainRepository` (Firebase Realtime Database listeners) and state exposure in `MainViewModel` (`LiveData`) from UI controllers in `activities/`.
- **Dynamic Catalog & Adapters:** Uses `RecyclerView` with `CategoryAdapter`, `PopularAdapter`, and `CappuccinoAdapter` (2-column grid) alongside `Glide` for asynchronous image loading and `BannerModel`, `CategoryModel`, and `PopularModel` domain models.
- **Product Detail View (`PumpkinLatteActivity`):** Displays selected beverage metadata (title, description, rating, price, and hero image) with interactive size selection (`Small`, `Medium`, `Large`), quantity controls, and add-to-cart feedback.
- **Cart & Order Summary (`CartActivity`):** Supports per-item quantity adjustments for drinks and dynamically calculates subtotal, delivery fee, tax, and final order total.
- **Android Tech Stack:** Built with Kotlin, AndroidX AppCompat/ConstraintLayout, Material Components, Gradle Version Catalogs (`libs.versions.toml`), and Firebase Realtime Database.
