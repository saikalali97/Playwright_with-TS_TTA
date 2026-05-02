# Playwright with TypeScript - Custom TTA Reporter

A comprehensive Playwright test automation framework with a custom **TTA (The Testing Academy) Reporter** that generates beautiful, interactive HTML reports with screenshots, videos, and trace viewer support.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Setup](#setup)
- [Configuration](#configuration)
- [Running Tests](#running-tests)
- [Viewing Reports](#viewing-reports)
- [Report Features](#report-features)
- [Test Example](#test-example)

---

## 🎭 Overview

This project demonstrates a production-ready Playwright test automation framework with:
- ✅ Custom HTML report generation using **CustomTTAReporter**
- 📸 Automatic screenshot capture for failed and all tests
- 🎥 Video recording of test execution
- 📊 Detailed test metrics and statistics
- 🔍 Trace viewer for step-by-step debugging
- 🎨 Interactive dashboard with filters and search

### Test Suite Verified

The custom reporter has been tested with the **2_TTA_Bank.spec.ts** test file which verifies:
- User sign-up functionality
- Balance verification after fund transfer
- Banking application workflows

---

## ✨ Features

### Dashboard Statistics
- **Total Tests**: Count of all executed tests
- **Passed Tests**: Number of successful tests with green badge
- **Failed Tests**: Number of failed tests with red badge
- **Skipped Tests**: Number of skipped tests
- **Pass Rate**: Success percentage (e.g., 100.0%)
- **Duration**: Total execution time

### Execution Metadata
- 🌐 **Environment**: Test environment (UAT, Production, etc.)
- 🌍 **Browser**: Browser name (Chromium, Firefox, WebKit)
- 💻 **Platform**: Operating system (Windows, Mac, Linux)
- 👷 **Workers**: Number of parallel workers
- 🆔 **Run ID**: Unique identifier for the test run
- 📅 **Started**: Timestamp of test execution

### Test Results Table
| Column | Details |
|--------|---------|
| **S.No** | Serial number |
| **Suite** | Test suite/describe block |
| **Test Name** | Individual test name |
| **Author** | Test author (configurable) |
| **Priority** | Test priority (P0, P1, P2, Smoke) |
| **Tags** | Custom test tags |
| **File** | File path with line number |
| **Start Time** | Test start timestamp |
| **End Time** | Test end timestamp |
| **Duration** | Execution time |
| **Status** | Pass/Fail/Skip badge |
| **Screenshot** | 📷 View captured screenshot |
| **Video** | ▶️ Play execution video |
| **Trace** | 📁 View trace file |

### Interactive Filters
- **Priority Filters**: All, P0, P1, Smoke
- **Status Filters**: All, Passed (✅), Failed (❌), Skipped (⏭️)
- **Real-time filtering** of test results

### Media Capture
- 📸 **Screenshots**: On all tests or failures only
- 🎥 **Videos**: WebM format with test execution recording
- 📁 **Traces**: Playwright trace files for debugging

---

## 🚀 Setup

### Prerequisites
- Node.js 16+ 
- npm or yarn
- Playwright browsers installed

### Installation

```bash
# Clone or navigate to project directory
cd Playwright-with-TS

# Install dependencies
npm install

# Install Playwright browsers
npx playwright install
```

---

## ⚙️ Configuration

### playwright.config.ts

The custom reporter is configured in `playwright.config.ts`:

```typescript
export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  
  // Custom TTA Reporter enabled
  reporter: [['./CustomTTAReporter.ts'], ['html']],
  
  use: {
    trace: 'on',           // Capture traces for all tests
    screenshot: 'on',      // Capture screenshots for all tests
    video: 'on',           // Record videos for all tests
    headless: false        // Run in headed mode
  },
  
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
  ],
});
```

### Capture Options

**Screenshots:**
- `'on'` - Capture for all tests
- `'only-on-failure'` - Capture only failed tests
- `'off'` - Disable screenshots

**Videos:**
- `'on'` - Record all tests
- `'retain-on-failure'` - Keep videos only for failed tests
- `'off'` - Disable video recording

**Traces:**
- `'on'` - Capture for all tests
- `'on-first-retry'` - Capture on retry
- `'off'` - Disable traces

---

## 🧪 Running Tests

### Run All Tests
```bash
npx playwright test
```

### Run Specific Test File
```bash
npx playwright test tests/Practice/2_TTA_Bank.spec.ts
```

### Run with Specific Browser
```bash
npx playwright test --project=chromium
```

### Run in Debug Mode
```bash
npx playwright test --debug
```

### Run with Headed Mode (see browser)
```bash
npx playwright test --headed
```

### Run Single Test
```bash
npx playwright test -g "verify balance after transfering amount"
```

---

## 📊 Viewing Reports

### View Custom TTA Report
```bash
npx playwright show-report tta-report
```

This opens the custom report at `http://localhost:9323` with:
- Interactive dashboard
- Test results table
- Media viewer (screenshots, videos)
- Trace viewer

### Report Locations
- **Latest Report**: `tta-report/index.html` (redirect to latest)
- **Timestamped Reports**: `tta-report/report_YYYYMMDD_HHMMSS.html`
- **History**: `tta-report/history.html`
- **Screenshots**: `tta-report/screenshots/`
- **Videos**: `tta-report/videos/`
- **Traces**: `tta-report/traces/`

---

## 🎯 Report Features

### Dashboard Screenshots

#### Test Execution Summary
The report displays comprehensive statistics:
- ✅ 1 test passed
- ❌ 0 tests failed  
- ⏭️ 0 tests skipped
- 📈 100.0% pass rate
- ⏱️ 15 seconds execution time

#### Execution Environment
```
Environment: 🌐 UAT
Browser: 🌍 Chromium
Platform: Windows
Workers: 8
Run ID: 20260502_121451
Started: May 02, 2026, 12:14:51
```

#### Test Results Table
Shows detailed information about each test:
- Serial number
- Test name and suite
- Author and priority
- File path with line number
- Execution times
- Status badge (green for passed)

### Interactive Features

#### 🎯 Filters
- Filter by priority (P0, P1, Smoke)
- Filter by status (Passed, Failed, Skipped)
- Real-time result filtering

#### 📸 Screenshot Viewer
- Click "📷 View" to open screenshot
- Full modal view with zoom capability
- Close with Esc key or click outside

#### 🎥 Video Player
- Click "▶️ Play" to open video
- Embedded player with controls
- Full-screen capability

#### 📁 Trace Viewer
- Click "📁 View" to open Playwright Trace Viewer
- Step-by-step execution replay
- DOM snapshots at each step
- Network requests and console logs

---

## 🧬 Test Example: 2_TTA_Bank.spec.ts

### Test Scenario
This test verifies banking functionality:

```typescript
import { test, expect } from "@playwright/test"

test('verify balance after transfering amount', async ({ page }) => {
  // Navigate to banking app
  await page.goto("https://tta-bank-digital-973242068062.us-west1.run.app/")
  
  // Sign up new account
  await page.getByRole('button', { name: 'Sign Up' }).click()
  await page.getByRole('textbox', { name: 'John Doe' }).fill("Sai Kumar")
  await page.getByRole('textbox', { name: 'you@example.com' }).fill("saik@gmail.com")
  await page.getByRole('textbox', { name: '••••••••' }).fill("Saikumar@97")
  await page.getByRole('button', { name: 'Create Account' }).click()
  
  // Capture initial balance
  const initial_balance = parseFloat(
    (await page.getByRole('heading', { name: '$50,000.00' }).textContent())
      ?.replace(/[$,]/g, '') || '0'
  )
  
  // Transfer funds
  await page.getByRole('button', { name: 'Transfer Funds' }).click()
  await page.getByPlaceholder('0.00').fill("5000")
  await page.getByRole('button', { name: 'Continue' }).click()
  
  // Capture transfer amount
  const transfer_amount = parseFloat(
    (await page.getByText('$5000.00', { exact: true }).textContent())
      ?.replace(/[$,]/g, '') || '0'
  )
  
  // Confirm transfer
  await page.getByRole('button', { name: 'Confirm Transfer' }).click()
  await page.getByRole('button', { name: 'Dashboard' }).click()
  
  // Verify final balance
  const final_balance = parseFloat(
    (await page.getByRole('heading', { name: '$45,000.00' }).textContent())
      ?.replace(/[$,]/g, '') || '0'
  )
  
  // Assert balance calculation
  expect(final_balance).toBe(initial_balance - transfer_amount)
  
  // Wait for trace capture
  await page.waitForTimeout(5000)
})
```

### Test Results
```
✅ PASSED - verify balance after transfering amount
Duration: 12-15 seconds
Status: Success (100% pass rate)
Media: Screenshot ✓ | Video ✓ | Trace ✓
```

---

## 📁 Project Structure

```
Playwright-with-TS/
├── tests/
│   ├── 01_Basics/
│   │   ├── Lab209.spec.ts
│   │   ├── Lab210_Test_Annoations.spec.ts
│   │   └── Util.ts
│   ├── 02_first_tests/
│   │   ├── 211_First_Running_Test.spec.ts
│   │   ├── 212_Browser_Context_Pages.spec.ts
│   │   └── ...
│   ├── 03_Locators_Commands/
│   │   ├── 219_Commands.spec.ts
│   │   └── ...
│   ├── 04_Session_Storage/
│   │   └── ...
│   └── Practice/
│       ├── 1_first.spec.ts
│       └── 2_TTA_Bank.spec.ts
├── CustomTTAReporter.ts    # Custom report generator
├── playwright.config.ts     # Playwright configuration
├── package.json            # Dependencies
├── tta-report/             # Generated reports
│   ├── index.html          # Latest report (redirect)
│   ├── history.html        # Report history
│   ├── report_*.html       # Timestamped reports
│   ├── screenshots/        # Captured screenshots
│   ├── videos/             # Recorded videos
│   └── traces/             # Trace files
└── README.md               # This file
```

---

## 🔧 Troubleshooting

### Port Already in Use
If `npx playwright show-report tta-report` fails with port error:

```bash
# The server is already running. Kill the process:
netstat -ano | findstr :9323  # Find the PID
taskkill /PID <PID> /F         # Kill the process

# Or use a different port:
npx playwright show-report tta-report --port 9324
```

### No Trace Files Generated
Ensure `trace: 'on'` is set in `playwright.config.ts`:

```typescript
use: {
  trace: 'on',  // Must be 'on' to capture for all tests
}
```

### Videos Not Appearing
Verify video setting:

```typescript
use: {
  video: 'on',  // or 'retain-on-failure'
}
```

---

## 📚 Resources

- [Playwright Documentation](https://playwright.dev)
- [The Testing Academy](https://thetestingacademy.com)
- [Playwright Reporters](https://playwright.dev/docs/test-reporters)
- [Trace Viewer](https://playwright.dev/docs/trace-viewer)

---

## 👤 Author

**Custom TTA Reporter** created by **Pramod Dutta**  
[The Testing Academy](https://thetestingacademy.com)

---

## 📝 License

This project is part of The Testing Academy framework.

---

## ✅ Verification Status

- ✅ Custom Reporter Integration: **COMPLETED**
- ✅ Screenshot Capture: **ENABLED**  
- ✅ Video Recording: **ENABLED**
- ✅ Trace Viewer: **ENABLED**
- ✅ Test Example: **2_TTA_Bank.spec.ts** - **PASSED**
- ✅ Report Generation: **WORKING**
- ✅ Interactive Dashboard: **FUNCTIONAL**
- ✅ Filter & Search: **OPERATIONAL**

---

**Last Updated**: May 02, 2026  
**Test Framework**: Playwright with TypeScript  
**Report Format**: Custom HTML with Real-time Updates
