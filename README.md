# ಮನೆ ಬಜೆಟ್ (Mane Budget) 2.5

## GitHub ಗೆ ಹಾಕುವುದು
1. ಹೊಸ repository ಮಾಡಿ: `mane-budget` (ಈ app ಗೆ ಮಾತ್ರ).
2. Add file → Upload files: zip ಒಳಗಿನ ಎಲ್ಲಾ files ಹಾಕಿ → Commit.
3. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
4. ಕೆಲವು ನಿಮಿಷಗಳ ನಂತರ `https://<username>.github.io/mane-budget/` ತೆರೆಯಿರಿ.
5. Android Chrome → ⋮ → Add to Home screen / Install app.

## ಗಮನಿಸಿ
- ಡೇಟಾ ಈ ಫೋನ್‌ನ browser ನಲ್ಲಿ ಮಾತ್ರ ಇರುತ್ತದೆ. Browser data ಅಳಿಸಿದರೆ ಹೋಗುತ್ತದೆ; ವಾರಕ್ಕೊಮ್ಮೆ Backup ತೆಗೆಯಿರಿ.
- Claude ನಲ್ಲಿ ಹಾಕಿದ ಡೇಟಾ ತರಲು: ಅಲ್ಲಿ ⚙ → Backup, ಇಲ್ಲಿ ⚙ → Restore.
- Backup file ಗಳನ್ನು GitHub ಗೆ ಹಾಕಬೇಡಿ.

## Google Drive ಜೋಡಣೆ (ಒಂದು ಬಾರಿ)
1. https://console.cloud.google.com → New project "Mane Budget".
2. APIs & Services → Library → Google Drive API → Enable.
3. Google Auth Platform (OAuth consent screen): External; app name ಮತ್ತು ನಿಮ್ಮ email; Audience → Test users → ನಿಮ್ಮ Gmail ಸೇರಿಸಿ.
4. Clients → Create client → Web application → Authorized JavaScript origins: `https://<username>.github.io` (ಕೊನೆಯಲ್ಲಿ / ಅಥವಾ repository ಹೆಸರು ಬೇಡ) → Create.
5. Client ID copy ಮಾಡಿ, app ನಲ್ಲಿ ⚙ → Google Drive → ID ಉಳಿಸಿ → Drive ಗೆ ಉಳಿಸಿ → ನಿಮ್ಮ account ಆರಿಸಿ Allow.
Client secret ಬೇಕಿಲ್ಲ; ಅದನ್ನು ಎಲ್ಲೂ ಹಾಕಬೇಡಿ.

Restore: ⚙ → Restore → file ಆರಿಸಿ → Drive → Home Budget → ವರ್ಷ → ತಿಂಗಳು.

## Update
- ನೆಟ್ ಇರುವಾಗ ಆ್ಯಪ್ ತೆರೆದರೆ ಹೊಸ ಆವೃತ್ತಿ ತಾನಾಗಿ ಬರುತ್ತದೆ, entries ಹಾಗೆಯೇ ಇರುತ್ತವೆ.
- ಫೋನ್‌ನ install ಆದ ಆ್ಯಪ್‌ನಲ್ಲಿ ಮೇಲಿನಿಂದ ಕೆಳಗೆ ಎಳೆದು ಬಿಟ್ಟರೆ ಆಗಲೇ update ನೋಡುತ್ತದೆ.
- Update ಆದಾಗ "ಮನೆ ಬಜೆಟ್ X ಗೆ update ಆಗಿದೆ" ಎಂದು ತೋರಿಸುತ್ತದೆ.

## 2.5
- Home Stock ನ Rent Received ಆದಾಯ ತಾನಾಗಿ ಬರುತ್ತದೆ.

## 2.4
- Bank RD – ನನ್ನದು ವಿಭಾಗ, Post Office SB ಖಾತೆ; Home Stock ನ RD ಹೂಡಿಕೆ entry ತಾನಾಗಿ ಬರುತ್ತದೆ.

## 2.3
- Lab test, scan, clinic ಖರ್ಚುಗಳು (account ಹೆಸರು ಅಥವಾ Note ನಲ್ಲಿದ್ದರೆ) ವೈದ್ಯಕೀಯ ವಿಭಾಗಕ್ಕೆ.

## 2.2
- Backup ಪುಟದಲ್ಲಿ "Google Drive ಗೆ ಕಳುಹಿಸಿ" ಬಟನ್ (ಫೋನ್‌ನ Share ಮೂಲಕ; Client ID ಹಾಕಿದ್ದರೆ ನೇರವಾಗಿ).

## 2.1
- Home Stock ನ Expense Helper / Smart Entry ಖರ್ಚುಗಳು (Cash / Bank ನಿಂದ ಕೊಟ್ಟವು) ತಾನಾಗಿ ಬರುತ್ತವೆ.

## 2.0
- File ಆರಿಸದೆ ಎಲ್ಲಾ app ಗಳ backup: ಬಟನ್ ಒತ್ತಿದಾಗ, ಮತ್ತು ದಿನಕ್ಕೊಮ್ಮೆ ರಾತ್ರಿ 10 ರದ್ದು (app ತೆರೆದಿಲ್ಲದಿದ್ದರೆ ಮುಂದೆ ತೆರೆದಾಗ). ಕೊನೆಯ 7 ದಿನದ ಪ್ರತಿಗಳು ಇದೇ ಫೋನ್‌ನಲ್ಲಿ.

## 1.9
- ಬಜೆಟ್‌ನಲ್ಲಿ type ಮಾಡುವ box ಇಲ್ಲ; ಎಲ್ಲವೂ ತಾನಾಗಿ. ಕೈಯಾರೆ: ಹಣ ಹೊಂದಿಸಿ.

## 1.8
- ಯೋಜನೆಯ ಖಾಲಿ box ನಲ್ಲಿ ಆ ತಿಂಗಳ ಖರ್ಚು ತಾನಾಗಿ ಕಾಣುತ್ತದೆ.

## 1.7
- ಹಣ ಹೊಂದಿಸಿ (Cash / Bank ವ್ಯತ್ಯಾಸ).

## 1.6
- ತಿಂಗಳ ಯೋಜನೆ ತಾನಾಗಿ ತುಂಬುತ್ತದೆ.

## 1.5
- ಒಂದೇ app: ಮುಖಪುಟದಿಂದ ಸಂಬಳ, ಮನೆ ಸ್ಟಾಕ್, SIP ತೆರೆಯುತ್ತವೆ.
- ಅವುಗಳ ದಾಖಲೆ ತಾನಾಗಿ ಬಜೆಟ್‌ಗೆ ಬರುತ್ತದೆ.
- ಕೊಟ್ಟ ಹಣ, ಲೆಕ್ಕ ಸಿಗದ ಹಣ, Credit card, ಉಳಿತಾಯ.
- ನಾಲ್ಕು app ಗಳಿಗೆ ಒಂದೇ backup (ಆದೇಶದ PDF ಸೇರಿ).

- 2.6: head-wise income and expenses; balance carries forward by itself; opening money can be tapped and edited.
- 2.7: every Home Stock income and expense account is its own head in the budget.
- 2.8: entries moved to another Home Stock account move here too.
- 2.9: all Home Stock investment accounts show under savings, with their own head-wise list.
- 2.10: RD - Roopa is its own savings head.
- 2.11: Help tab in the bottom bar, menu by menu with examples; Adjust is on the home card.
- 2.12: EMI, loans, card bills, money given and got back come in from Home Stock.
- 2.13: no money entry buttons here (except adjust); entries come from the other apps.
- 2.14: a scheduled head with a due day gets the Home Stock payment of the same name.
- 2.15: cash withdrawals and deposits entered in Home Stock come in as transfers.
- 2.16: Home Stock daily and monthly buys come out of the bank unless Cash was chosen.
