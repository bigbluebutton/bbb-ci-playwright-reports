# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: learningdashboard/learningdashboard.spec.ts >> Learning Dashboard >> Unsupported locale uses the packaged fallback
- Location: learningdashboard/learningdashboard.spec.ts:44:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: locator('button[data-test="downloadSessionDataDashboard"]')
Expected: visible
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" locator('button[data-test="downloadSessionDataDashboard"]') with timeout 10000ms
  - waiting for locator('button[data-test="downloadSessionDataDashboard"]')

```

```yaml
- img
- heading "Data is no longer available" [level=3]
```

# Test source

```ts
  1   | import { expect } from '@playwright/test';
  2   | 
  3   | import { elements as e } from '../core/elements';
  4   | import { initializePages } from '../core/helpers';
  5   | import { test } from '../core/setup/fixtures';
  6   | import { constants as c } from '../parameters/constants';
  7   | import { LearningDashboard } from './learningdashboard';
  8   | 
  9   | test.describe.parallel('Learning Dashboard', { tag: '@ci' }, () => {
  10  |   let learningDashboard: LearningDashboard;
  11  | 
  12  |   test.beforeEach(async ({ browser, context }, testInfo) => {
  13  |     learningDashboard = new LearningDashboard(browser, context);
  14  |     await initializePages(learningDashboard, browser, { createParameter: c.recordMeeting, testInfo });
  15  |     await learningDashboard.getDashboardPage();
  16  |   });
  17  | 
  18  |   test('Check message', async () => {
  19  |     await learningDashboard.writeOnPublicChat();
  20  |   });
  21  | 
  22  |   test('User Time On Meeting', async () => {
  23  |     await learningDashboard.userTimeOnMeeting();
  24  |   });
  25  | 
  26  |   // eslint-disable-next-line no-empty-pattern
  27  |   test('Polls', async ({}, testInfo) => {
  28  |     await learningDashboard.initUserPage(learningDashboard.modPage.context, { isRecording: true, testInfo });
  29  |     await learningDashboard.polls();
  30  |   });
  31  | 
  32  |   test('Basic Infos', async () => {
  33  |     await learningDashboard.basicInfos();
  34  |   });
  35  | 
  36  |   test('Overview', async () => {
  37  |     await learningDashboard.overview();
  38  |   });
  39  | 
  40  |   test('Download Session Learning Dashboard', async () => {
  41  |     await learningDashboard.downloadSessionLearningDashboard();
  42  |   });
  43  | 
  44  |   test('Unsupported locale uses the packaged fallback', async () => {
  45  |     const { page } = learningDashboard.dashboardPage;
  46  |     const localeRequests: string[] = [];
  47  |     page.on('request', (request) => {
  48  |       if (request.url().includes('/html5client/locales/')) localeRequests.push(request.url());
  49  |     });
  50  |     const dashboardUrl = new URL(page.url());
  51  |     dashboardUrl.searchParams.set('lang', 'not-a-packaged-locale');
  52  |     await page.goto(dashboardUrl.toString());
  53  | 
  54  |     const downloadButton = page.locator(e.downloadSessionLearningDashboard);
> 55  |     await expect(downloadButton).toBeVisible();
      |                                  ^ Error: expect(locator).toBeVisible() failed
  56  |     await Promise.all([page.waitForEvent('download'), downloadButton.click()]);
  57  | 
  58  |     const packagedEnglishLocale = new URL('/html5client/locales/en.json', dashboardUrl).toString();
  59  |     expect(localeRequests.length).toBeGreaterThan(0);
  60  |     expect(localeRequests.every((url) => url === packagedEnglishLocale)).toBeTruthy();
  61  |   });
  62  | 
  63  |   test('Region locale keeps Intl formatting', async () => {
  64  |     const { page } = learningDashboard.dashboardPage;
  65  |     const localeRequests: string[] = [];
  66  |     page.on('request', (request) => {
  67  |       if (request.url().includes('/html5client/locales/')) localeRequests.push(request.url());
  68  |     });
  69  |     const dashboardUrl = new URL(page.url());
  70  |     dashboardUrl.searchParams.set('lang', 'pt-BR');
  71  |     await page.goto(dashboardUrl.toString());
  72  | 
  73  |     await expect(page.locator(e.downloadSessionLearningDashboard)).toBeVisible();
  74  |     await expect(page.locator('[data-test="meetingDateDashboard"]')).toHaveText(/\d{1,2} de [a-zç]+\.? de \d{4}/i);
  75  |     const packagedRegionLocale = new URL('/html5client/locales/pt_BR.json', dashboardUrl).toString();
  76  |     expect(localeRequests).toContain(packagedRegionLocale);
  77  |   });
  78  | 
  79  |   test('Translated download label is rendered as text', async () => {
  80  |     const { page } = learningDashboard.dashboardPage;
  81  |     const translatedLabel = '<strong data-label-marker>Updated</strong>';
  82  |     await page.route(/\/html5client\/locales\/en\.json(?:\?.*)?$/, (route) =>
  83  |       route.fulfill({
  84  |         contentType: 'application/json',
  85  |         body: JSON.stringify({
  86  |           'app.learningDashboard.downloadSessionDataLabel': 'Download Session Data',
  87  |           'app.learningDashboard.sessionDataDownloadedLabel': translatedLabel,
  88  |         }),
  89  |       }),
  90  |     );
  91  |     const dashboardUrl = new URL(page.url());
  92  |     dashboardUrl.searchParams.set('lang', 'en');
  93  |     await page.goto(dashboardUrl.toString());
  94  | 
  95  |     const downloadButton = page.locator(e.downloadSessionLearningDashboard);
  96  |     await Promise.all([page.waitForEvent('download'), downloadButton.click()]);
  97  |     const label = downloadButton.locator('span');
  98  |     await expect(label).toHaveText(translatedLabel);
  99  |     await expect(label.locator('[data-label-marker]')).toHaveCount(0);
  100 |   });
  101 | });
  102 | 
```