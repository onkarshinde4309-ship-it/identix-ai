# IdentiX AI — Development Plan
Drafted 2027-01-01 at Omkar's request. Omkar locked the scope below
and said "Ho bro, aata build suru kar" on 2027-01-01; build started as
the Space `identix-ai` (fresh build — he chose building over sending
old code/PPT first).
**Locked 2027-01-01: goal is a strong portfolio demo only** (not a real
product, not hackathon-first), **but it must look and work like a real
app — it must not look like a demo** (Omkar, same day). No "demo"
branding in the app UI, no fake/sample-looking screens, no dead
buttons. It should impress a recruiter in under a minute and link from
the IdentiX card on his main portfolio
(https://omkarshindee-portfolio.vercel.app).

## What it is
IdentiX AI is Omkar's AI-based fake identity / document screening system
(OCR + OpenCV + machine learning + face verification), presented at
Smart India Hackathon. No IdentiX code was found in this workspace on
2027-01-01; whether Omkar has code/PPT elsewhere (laptop, GitHub, team)
is still to confirm.

## Honest positioning (important)
- IdentiX is a *screening / tamper-detection assistant*, not official
  government verification. It must never claim it officially verifies
  Aadhaar/PAN/etc. unless an authorised source (e.g. DigiLocker / an
  approved KYC provider) is actually integrated later.
- Output is a risk score with reasons (Low / Medium / High), never a
  hard "100% fake / 100% real" claim.
- Privacy first: consent before upload, mask document numbers, do not
  store full Aadhaar numbers, history kept on-device with masked data
  and clear/delete controls. Test only with sample / self-made fake
  documents, never other people's real documents.

## Scope (locked goal: portfolio demo that feels like a real app)
Real-app shell, every screen working:
1. App home/dashboard: greeting, total checks, recent verifications,
   risk summary, "New Verification" as the main action. Mobile bottom
   navigation / desktop sidebar (Dashboard, Verify, History, Reports,
   Settings) — all functional, no dead buttons.
2. Verify flow (step-by-step like a real product): choose document
   type (**Certificate** or **College ID** — both locked 2027-01-01,
   Omkar added college ID after certificate) → upload/capture →
   scanning with real progress → result. Built-in samples: clean +
   edited certificate and clean + edited college ID (all self-made,
   fictional people/institute), presented as normal test documents
   inside the flow, not as a "demo" banner.
3. Real checks, not fake animation: image quality (blur/glare/crop);
   OCR fields (certificate: candidate name, course, institute, date,
   certificate ID, grade/marks; college ID: student name, course,
   institute, ID number masked, validity); **QR check — decode the
   document's QR and match its data against the OCR fields** (clean
   samples match; edited samples have changed name/marks or ID details
   but the original QR, so the mismatch is a clear, honest high-risk
   reason); tamper/edited-region heatmap; seal/signature region
   presence on certificates; photo/face detection on college ID, with
   optional selfie face match only if a model test on Omkar's phone
   proves reliable. No face check on certificates (no photo).
4. Result/report screen: Low/Medium/High risk score with
   plain-language reasons, side-by-side original vs heatmap,
   downloadable PDF report, share option.
5. History: past checks saved on the device (masked data only),
   reopen/delete a report; empty state handled properly.
6. Settings/profile: language (Marathi/English), privacy controls
   (auto-delete, clear history), about IdentiX + Omkar + Smart India
   Hackathon story + GitHub — the portfolio context lives here and in
   the footer, not as demo branding across the app.
7. Link it from the IdentiX card on the main portfolio; code on GitHub
   with a proper README. Mobile-first, must work perfectly on Omkar's
   phone before it is called done.

Out of scope: payments/premium tiers, real-user document storage on a
server, official government verification claims. Login only if it adds
real-app feel without blocking a recruiter (e.g. optional/local
profile); never a wall before the first verification.

## Engine (locked 2027-01-01: browser real checks + real-app look)
OCR + image analysis run in the visitor's browser (e.g. Tesseract.js /
OpenCV.js class tools — final picks after a small accuracy/speed test
on Omkar's phone). Document never leaves the device — a strong privacy
point — no server cost, fast on Vercel, reliable portfolio link. QR
decoding in-browser (e.g. jsQR class tool) is part of the certificate
check. Only claim the tech actually used. Python backend and UI-only
options were considered and not chosen.

## Design (locked 2027-01-01: dark premium security look)
Dark navy/black app shell with green-teal trust accent; clean,
professional, not AI-looking; readable type, real-app spacing and
states (loading, empty, error, success). Distinct identity from the
white/orange portfolio and purple GavSuchana. Risk colours stay
semantic: green = low, amber = medium, red = high.

## After the build
- Omkar checks it on his phone (real-app feel, all four test documents,
  clean = low risk, edited = high risk with QR mismatch reason).
- Then: public share link, link from the portfolio IdentiX card,
  GitHub repo + README.
