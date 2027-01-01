# GrowthFuel

A mobile-first React + Tailwind CSS nutrition and wellbeing tracker. It runs entirely in the browser and stores user data in `localStorage`.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. To create a production build:

```bash
npm run build
npm run preview
```

## Included

- Onboarding and editable profile with age, sex calculation setting, weight/height units, activity and goal.
- Mifflin–St Jeor-based estimate, activity multiplier, teen growth buffer, and under-18 no-deficit guardrail.
- Daily energy/protein estimates, micronutrient checklist, gym/rest toggle and workout reminders.
- Hand-portion logging, starter food list, custom foods and favorites.
- 14-day baseline, full logging/check-in mode, monthly check-in guidance.
- Optional weigh-ins, weight trend chart and three-week fueling review.
- Doctor-summary copy, JSON backup/import, and local reset.

## Important health limitations

GrowthFuel is a self-tracking tool, not medical software. Mifflin–St Jeor is an adult resting-energy equation and is not a validated individual growth assessment for children or teens. The teen buffer and floor are rough software heuristics, not clinical recommendations. Do not use the app to prescribe calorie restriction or assess growth. Under-18 fat-loss goals are disabled and forced to maintenance. Teen energy needs vary substantially with development, and a pediatric clinician or registered dietitian should interpret growth and nutrition needs.

The food database and hand portions are rough estimates. Vitamin D is a reference target only; this version does not calculate vitamin D from foods. The three-week prompt is deliberately a review reminder, not an automatic instruction that everyone should gain weight.

## Privacy

No account or backend is used. Data remains in the current browser's local storage unless the user exports it. Do not use shared/public devices for sensitive personal tracking.

## Install on your phone

GrowthFuel is configured as a Progressive Web App (PWA). After the app is deployed to an HTTPS website:

- **Android (Chrome):** open the website, tap the browser menu (⋮), then choose **Install app** or **Add to Home screen**.
- **iPhone (Safari):** open the website, tap **Share**, then **Add to Home Screen**.

The app shell is cached for offline launching after the first successful visit. Your tracking data remains in the browser's local storage on that device. A PWA must be served from HTTPS (or localhost); opening the project files directly from a phone's file manager will not enable installation.
