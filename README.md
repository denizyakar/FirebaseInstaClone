# FirebaseInstaClone

A functional and simple Instagram clone built with Swift and Firebase.

## Features
* **Authentication:** Sign Up, Sign In, Logout, and persistent session management.
* **Feed:** Real-time fetching of user posts ordered by date.
* **Media:** Image upload to Firebase Storage; efficient caching with SDWebImage.
* **Interaction:** Like system and commenting capability.

## Tech Stack
* Swift & UIKit (Storyboard)
* Firebase (Auth, Firestore, Storage)
* CocoaPods & SDWebImage

## Setup
`GoogleService-Info.plist` is excluded for security.

1. Clone the repository.
2. Run `pod install` in the terminal.
3. Add your own `GoogleService-Info.plist` file from Firebase Console to the project root.
4. Open `FirebaseInstaClone.xcworkspace` and run.
