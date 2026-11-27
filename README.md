# Fantasy11 - Flutter Login Flow

Dream11-style fantasy sports app starter with phone OTP login.

## Structure
- lib/main.dart          → App entry, theme
- lib/screens/login_screen.dart   → Phone number input
- lib/screens/otp_screen.dart     → 4-digit OTP verification
- lib/screens/home_screen.dart    → Home with matches (after login)

## Setup
1. flutter create fantasy11
2. Copy lib/ files into your project
3. flutter pub get
4. flutter run

## Production TODO
- Wire OTP to Firebase Auth (phone verification) or backend (MSG91/Twilio)
- Store session token, add auto-login
- Add Google/Apple/email sign-in
- KYC + 18+ age gate, responsible-play checks


## Live scores
- lib/services/live_score_api_service.dart → REST calls to your data provider
- lib/models/live_match.dart               → score parsing model
- lib/screens/live_score_screen.dart       → auto-refreshing live screen (polls every 30s)

Get an API key from cricapi.com (free tier) or entitysport.com (production),
then paste it into LiveScoreApiService._apiKey.
