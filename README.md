# Register Jatha Sewadars

A screen for entering the details of a Sewa Jatha (the group of sewadars going for sewa from a Satsang centre). It replaces the paper **Nominal Roll – Sewa Jatha** form.

The screen is one static HTML file (`index.html`) with no dependencies or build step. Its styling matches the app's existing screens (for example, *Update Sewadar*).

## How to run

Open `index.html` in any modern browser.

To host it with **GitHub Pages**:
1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Source**, choose *Deploy from a branch*. Pick your branch and the folder that holds `index.html`.
4. The page will be served at `https://<username>.github.io/<repo>/`.

## Screen layout

### 1. Satsang Centre
| Field | Type | Behaviour |
|---|---|---|
| From Satsang Place * | Dropdown | List of Satsang centres |
| Area * | Dropdown | Filled in from the chosen centre; can be changed |
| Zone | Read-only | Filled in automatically from the centre or area |

### 2. Approval Letter
| Field | Type |
|---|---|
| Approval Letter No. * | Text |
| Letter Dated * | Date |
| Attach Letter | File upload (PDF or image) |

### 3. Jatha Details
The three groups are separated by a line.

- **Name of Jathedars:** Jathedar 1 * (required), plus optional Jathedar 2 and Jathedar 3
- **Vehicle:** Type of Vehicle (Bus, Mini Bus, Tempo Traveller, Car, Train, Other), Vehicle No., Name of Driver
- **Sewa:**
  - Place of Sewa * (Bhayander or Mumbai)
  - Duration From * and To *
  - **No. of Days**, worked out automatically and counting both the first and last day
  - Department (optional)

### 4. List of Sewadars
Columns: SR · Full Name * · Middle Name · Gender * · Age * · Mobile No. * · Aadhar Card No. · Address

- Shows **5 rows** by default. **+ Add Row** adds more, and **×** removes a row (at least one row always stays).
- Names are kept exactly as typed.
- **Mobile No.** takes digits only, up to 10.
- **Aadhar** takes up to 12 digits and is shown as `XXXX XXXX XXXX`.
- A counter shows how many sewadars have been entered.
- **Jathedar pill:** a sewadar whose Full Name matches one of the Jathedar names gets a blue *Jathedar* pill.
  - Capitals and extra spaces don't affect the match.
  - It still matches when the Jathedar name includes that row's middle name.
- There is a declaration checkbox: *"The identity, age and physical fitness of each Sewadar is hereby confirmed."*

### Actions
- **Save Draft:** shows a confirmation message. This is a placeholder; nothing is saved yet.
- **Submit:** checks the form, then shows a success message.

## What Submit checks
- All required fields in sections 1–3 are filled in.
- The To date is not before the From date.
- At least one sewadar row is filled in.
- In each row that has any data:
  - Full Name, Gender and Age (above 0) are filled in.
  - Mobile No. is exactly 10 digits.
  - Aadhar, if entered, is exactly 12 digits.
- The declaration checkbox is ticked.

Fields that fail are highlighted in red, and a short message appears in the bottom-right corner.

## Sample data and backend work still needed
- The Satsang centre list (`CENTRES` in the `<script>` block) is **sample data**. Every centre is set to Zone III. Replace this list with the real centre master from the backend.
- The Place of Sewa options (Bhayander, Mumbai) are typed directly into the page.
- Nothing is sent to a server yet. To connect a backend, replace the `submit` and `saveDraft` handlers with API calls.
- The top navigation bar is a static copy of the app's header, shown only for context.

## Files
```
index.html   – the complete screen (HTML, CSS and JavaScript)
README.md    – this file
```
