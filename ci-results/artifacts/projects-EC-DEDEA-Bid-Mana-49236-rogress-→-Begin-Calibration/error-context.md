# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: projects/EC-DEDEA-Bid-Management/test-plans/tender-process/ecdedea-tender-process.spec.ts >> ECDEDEA-TP — EC DEDEA Bid Management (Tender Process) >> TC-10: BEC: Monitor Evaluation Progress → Begin Calibration
- Location: projects/EC-DEDEA-Bid-Management/test-plans/tender-process/ecdedea-tender-process.spec.ts:651:3

# Error details

```
Test timeout of 120000ms exceeded.
```

```
Error: locator.getAttribute: Test timeout of 120000ms exceeded.
Call log:
  - waiting for getByRole('row').filter({ hasText: 'ECDEDEA Automated Tender' }).filter({ hasText: 'Monitor Evaluation Progress' }).first().getByRole('link').first()

```

# Page snapshot

```yaml
- generic [active] [ref=f2e1]:
  - alert [ref=f2e2]
  - generic [ref=f2e5]:
    - complementary [ref=f2e6]:
      - menu [ref=f2e10]:
        - menuitem "appstore PMR&E" [ref=f2e11] [cursor=pointer]:
          - img "appstore" [ref=f2e12]
          - generic [ref=f2e15]: PMR&E
        - menuitem "apartment Workflows" [ref=f2e16] [cursor=pointer]:
          - img "apartment" [ref=f2e17]
          - generic [ref=f2e20]: Workflows
        - menuitem "snippets Leave Gratuity" [ref=f2e21] [cursor=pointer]:
          - img "snippets" [ref=f2e22]
          - generic [ref=f2e25]: Leave Gratuity
        - menuitem "database Sundry Payments" [ref=f2e26] [cursor=pointer]:
          - img "database" [ref=f2e27]
          - generic [ref=f2e30]: Sundry Payments
        - menuitem "pic-center Bid Management" [ref=f2e31] [cursor=pointer]:
          - img "pic-center" [ref=f2e32]
          - generic [ref=f2e35]: Bid Management
        - menuitem "menu-unfold SupplyChain Management" [ref=f2e36] [cursor=pointer]:
          - img "menu-unfold" [ref=f2e37]
          - generic [ref=f2e40]: SupplyChain Management
        - menuitem "area-chart Reports and Dashboards" [ref=f2e41] [cursor=pointer]:
          - img "area-chart" [ref=f2e42]
          - generic [ref=f2e45]: Reports and Dashboards
        - menuitem "tool Administration" [ref=f2e46] [cursor=pointer]:
          - img "tool" [ref=f2e47]
          - generic [ref=f2e50]: Administration
        - menuitem "setting Configurations" [ref=f2e51] [cursor=pointer]:
          - img "setting" [ref=f2e52]
          - generic [ref=f2e55]: Configurations
      - img "menu-unfold" [ref=f2e58] [cursor=pointer]
    - generic [ref=f2e61]:
      - banner [ref=f2e62]:
        - generic [ref=f2e68]:
          - generic [ref=f2e70]:
            - button [ref=f2e71] [cursor=pointer]:
              - img "edit" [ref=f2e72]
            - paragraph [ref=f2e75] [cursor=pointer]: Shesha.Enterprise/header v3
            - generic [ref=f2e76]:
              - generic [ref=f2e77]: Live
              - img "close" [ref=f2e78] [cursor=pointer]
          - generic [ref=f2e89]:
            - link [ref=f2e95] [cursor=pointer]:
              - /url: /
            - generic [ref=f2e107]:
              - generic [ref=f2e108]:
                - generic [ref=f2e110]:
                  - generic [ref=f2e111]: Live Mode
                  - switch "Switch to Edit mode" [ref=f2e113] [cursor=pointer]
                - generic "Click to change view mode" [ref=f2e117] [cursor=pointer]:
                  - img "block" [ref=f2e118]
                  - generic [ref=f2e121]: Latest
              - generic [ref=f2e125]:
                - generic [ref=f2e126] [cursor=pointer]:
                  - text: Thabiso Maake
                  - img "down" [ref=f2e127]
                - img "user" [ref=f2e131]
      - main [ref=f2e134]:
        - generic [ref=f2e140]:
          - generic [ref=f2e142]:
            - button [ref=f2e143] [cursor=pointer]:
              - img "edit" [ref=f2e144]
            - paragraph [ref=f2e147] [cursor=pointer]: Shesha.Workflow/workflows-inbox v9
            - generic [ref=f2e148]:
              - generic [ref=f2e149]: Live
              - img "close" [ref=f2e150] [cursor=pointer]
          - generic [ref=f2e163]:
            - generic [ref=f2e165]:
              - heading "Incoming Items" [level=4] [ref=f2e171] [cursor=pointer]
              - generic [ref=f2e173]:
                - generic [ref=f2e176]:
                  - textbox [ref=f2e178]
                  - button [ref=f2e181] [cursor=pointer]:
                    - img "search" [ref=f2e183]
                - button [ref=f2e191] [cursor=pointer]:
                  - img "filter" [ref=f2e193]
                - button [ref=f2e201] [cursor=pointer]:
                  - img "sliders" [ref=f2e203]
                - list [ref=f2e206]:
                  - listitem [ref=f2e207]: 1-10 of 19 items
                  - listitem "Previous Page" [ref=f2e208]:
                    - button [disabled] [ref=f2e209]:
                      - img "left" [ref=f2e210]
                  - listitem "1" [ref=f2e213] [cursor=pointer]
                  - listitem "2" [ref=f2e215] [cursor=pointer]
                  - listitem "Next Page" [ref=f2e217] [cursor=pointer]:
                    - button [ref=f2e218]:
                      - img "right" [ref=f2e219]
                  - listitem [ref=f2e222]:
                    - generic "Page Size" [ref=f2e223] [cursor=pointer]:
                      - generic [ref=f2e224]:
                        - combobox "Page Size" [ref=f2e226]
                        - generic "10 / page" [ref=f2e227]
                - button [ref=f2e233] [cursor=pointer]:
                  - img "reload" [ref=f2e235]
            - button "download Export" [ref=f2e245] [cursor=pointer]:
              - img "download" [ref=f2e247]
              - generic [ref=f2e250]: Export
            - table [ref=f2e260]:
              - row [ref=f2e261]:
                - columnheader [ref=f2e262]
                - columnheader "Ref No" [ref=f2e263] [cursor=pointer]:
                  - text: Ref No
                  - separator [ref=f2e264]
                - columnheader "Initiator" [ref=f2e265] [cursor=pointer]:
                  - text: Initiator
                  - separator [ref=f2e266]
                - columnheader "Type" [ref=f2e267] [cursor=pointer]:
                  - text: Type
                  - separator [ref=f2e268]
                - columnheader "Name" [ref=f2e269] [cursor=pointer]:
                  - text: Name
                  - separator [ref=f2e270]
                - columnheader "Action Required" [ref=f2e271] [cursor=pointer]:
                  - text: Action Required
                  - separator [ref=f2e272]
                - columnheader "Received Date" [ref=f2e273] [cursor=pointer]:
                  - text: Received Date
                  - separator [ref=f2e274]
                - columnheader "Target Date" [ref=f2e275] [cursor=pointer]:
                  - text: Target Date
                  - separator [ref=f2e276]
                - columnheader "Status" [ref=f2e277] [cursor=pointer]:
                  - text: Status
                  - separator [ref=f2e278]
                - columnheader "Period In Possession" [ref=f2e279] [cursor=pointer]:
                  - text: Period In Possession
                  - separator [ref=f2e280]
              - rowgroup [ref=f2e281]:
                - row [ref=f2e282]:
                  - cell [ref=f2e283]:
                    - img "search" [ref=f2e285] [cursor=pointer]
                  - cell "LG2026/4563" [ref=f2e288]
                  - cell "QA LG Salary Compiler" [ref=f2e289]
                  - cell "Leave Gratuity" [ref=f2e290]
                  - cell [ref=f2e291]
                  - cell "HR Verifier" [ref=f2e292]
                  - cell "10/12/2026" [ref=f2e293]
                  - cell [ref=f2e299]
                  - cell "In Progress" [ref=f2e303]
                  - cell "8 day(s) ago" [ref=f2e304]
                - row [ref=f2e305]:
                  - cell [ref=f2e306]:
                    - img "search" [ref=f2e308] [cursor=pointer]
                  - cell "REF2026-1200" [ref=f2e311]
                  - cell "Maanda-awe Mamathuntsha" [ref=f2e312]
                  - cell "Tender Process" [ref=f2e313]
                  - cell "Tender REF2026-1200 - tender one" [ref=f2e314]
                  - 'cell "BEC: Monitor Evaluation Progress" [ref=f2e315]'
                  - cell "10/12/2026" [ref=f2e316]
                  - cell [ref=f2e322]
                  - cell "Evaluation In Progress" [ref=f2e326]
                  - cell "8 day(s) ago" [ref=f2e327]
                - row [ref=f2e328]:
                  - cell [ref=f2e329]:
                    - img "search" [ref=f2e331] [cursor=pointer]
                  - cell "REF2026-1134" [ref=f2e334]
                  - cell "Maanda-awe Mamathuntsha" [ref=f2e335]
                  - cell "Tender Process" [ref=f2e336]
                  - cell "Tender REF2026-1134 - ECDEDEA Automated Tender run-mxhh52ly - 90/10" [ref=f2e337]
                  - 'cell "BEC: Monitor Evaluation Progress" [ref=f2e338]'
                  - cell "10/12/2026" [ref=f2e339]
                  - cell [ref=f2e345]
                  - cell "Evaluation In Progress" [ref=f2e349]
                  - cell "8 day(s) ago" [ref=f2e350]
                - row [ref=f2e351]:
                  - cell [ref=f2e352]:
                    - img "search" [ref=f2e354] [cursor=pointer]
                  - cell "REF2026-1111" [ref=f2e357]
                  - cell "Maanda-awe Mamathuntsha" [ref=f2e358]
                  - cell "Tender Process" [ref=f2e359]
                  - cell "Tender REF2026-1111 - ECDEDEA Automated Tender run-mxhfwi5r - 90/10" [ref=f2e360]
                  - 'cell "BEC: Monitor Evaluation Progress" [ref=f2e361]'
                  - cell "10/12/2026" [ref=f2e362]
                  - cell [ref=f2e368]
                  - cell "Evaluation In Progress" [ref=f2e372]
                  - cell "8 day(s) ago" [ref=f2e373]
                - row [ref=f2e374]:
                  - cell [ref=f2e375]:
                    - img "search" [ref=f2e377] [cursor=pointer]
                  - cell "REF2026-0970" [ref=f2e380]
                  - cell "Maanda-awe Mamathuntsha" [ref=f2e381]
                  - cell "Tender Process" [ref=f2e382]
                  - cell "Tender REF2026-0970 - BID BID" [ref=f2e383]
                  - cell "Invite BEC members" [ref=f2e384]
                  - cell "10/12/2026" [ref=f2e385]
                  - cell [ref=f2e391]
                  - cell "Evaluation In Progress" [ref=f2e395]
                  - cell "8 day(s) ago" [ref=f2e396]
                - row [ref=f2e397]:
                  - cell [ref=f2e398]:
                    - img "search" [ref=f2e400] [cursor=pointer]
                  - cell "REF2026-0885" [ref=f2e403]
                  - cell "Maanda-awe Mamathuntsha" [ref=f2e404]
                  - cell "Tender Process" [ref=f2e405]
                  - cell "Tender REF2026-0885 - ECDEDEA Automated Tender run-mxecrb2v - 90/10" [ref=f2e406]
                  - cell "Invite BEC members" [ref=f2e407]
                  - cell "08/12/2026" [ref=f2e408]
                  - cell [ref=f2e414]
                  - cell "Evaluation In Progress" [ref=f2e418]
                  - cell "10 day(s) ago" [ref=f2e419]
                - row [ref=f2e420]:
                  - cell [ref=f2e421]:
                    - img "search" [ref=f2e423] [cursor=pointer]
                  - cell "REF2026-0906" [ref=f2e426]
                  - cell "Maanda-awe Mamathuntsha" [ref=f2e427]
                  - cell "Tender Process" [ref=f2e428]
                  - cell "Tender REF2026-0906 - ECDEDEA Automated Tender run-mxed9kvv - 90/10" [ref=f2e429]
                  - cell "Invite BEC members" [ref=f2e430]
                  - cell "08/12/2026" [ref=f2e431]
                  - cell [ref=f2e437]
                  - cell "Evaluation In Progress" [ref=f2e441]
                  - cell "10 day(s) ago" [ref=f2e442]
                - row [ref=f2e443]:
                  - cell [ref=f2e444]:
                    - img "search" [ref=f2e446] [cursor=pointer]
                  - cell "REF2026-1313" [ref=f2e449]
                  - cell "Maanda-awe Mamathuntsha" [ref=f2e450]
                  - cell "Tender Process" [ref=f2e451]
                  - cell "Tender REF2026-1313 - Test" [ref=f2e452]
                  - 'cell "BEC: Monitor Evaluation Progress" [ref=f2e453]'
                  - cell "01/09/2026" [ref=f2e454]
                  - cell [ref=f2e460]
                  - cell "Evaluation In Progress" [ref=f2e464]
                  - cell "3 month(s) ago" [ref=f2e465]
                - row [ref=f2e466]:
                  - cell [ref=f2e467]:
                    - img "search" [ref=f2e469] [cursor=pointer]
                  - cell "REF2026-1353" [ref=f2e472]
                  - cell "Maanda-awe Mamathuntsha" [ref=f2e473]
                  - cell "Tender Process" [ref=f2e474]
                  - cell "Tender REF2026-1353 - ECDEDEA Automated Tender run-msrqnp19 - 90/10" [ref=f2e475]
                  - cell "Invite BEC members" [ref=f2e476]
                  - cell "15/08/2026" [ref=f2e477]
                  - cell [ref=f2e483]
                  - cell "Evaluation In Progress" [ref=f2e487]
                  - cell "4 month(s) ago" [ref=f2e488]
                - row [ref=f2e489]:
                  - cell [ref=f2e490]:
                    - img "search" [ref=f2e492] [cursor=pointer]
                  - cell "REF2026-1328" [ref=f2e495]
                  - cell "Maanda-awe Mamathuntsha" [ref=f2e496]
                  - cell "Tender Process" [ref=f2e497]
                  - cell "Tender REF2026-1328 - ECDEDEA Automated Tender run-msrp2wxb - 90/10" [ref=f2e498]
                  - cell "Invite BEC members" [ref=f2e499]
                  - cell "14/08/2026" [ref=f2e500]
                  - cell [ref=f2e506]
                  - cell "Evaluation In Progress" [ref=f2e510]
                  - cell "4 month(s) ago" [ref=f2e511]
```

# Test source

```ts
  86  | // ───────────────────────── helpers (recorded live) ─────────────────────────
  87  | 
  88  | // The header view-mode selector toggles Live / Ready / Latest. Config-editing users must be on
  89  | // "Latest" or the workflow forms render stale fields. Plain evaluators sometimes have no toggle,
  90  | // so this is best-effort: it no-ops when the control is absent.
  91  | async function switchToLatest(page: Page) {
  92  |   const selector = page.getByTitle('Click to change view mode');
  93  |   if (!(await selector.isVisible({ timeout: 20000 }).catch(() => false))) return;
  94  |   if ((await selector.innerText().catch(() => '')).includes('Latest')) return;
  95  |   await expect(async () => {
  96  |     await selector.click();
  97  |     await page.getByRole('menuitem', { name: /^Latest/ }).click({ timeout: 5000 });
  98  |     await expect(selector).toContainText('Latest', { timeout: 5000 });
  99  |   }).toPass({ timeout: 30000 });
  100 |   await page.waitForLoadState('networkidle');
  101 | }
  102 | 
  103 | // "(press to upload)" opens a native file chooser; driving the chooser is more reliable than
  104 | // setInputFiles on the hidden AntD input, which intermittently fails to register.
  105 | async function uploadFile(page: Page, trigger: Locator, file: string) {
  106 |   const chooserPromise = page.waitForEvent('filechooser');
  107 |   await trigger.click();
  108 |   (await chooserPromise).setFiles(file);
  109 | }
  110 | 
  111 | // AntD DatePicker with showTime: .fill() does not commit to React state (a later re-render wipes
  112 | // it), so drive the panel — month → day cell → hour → OK.
  113 | async function pickAntDateTime(page: Page, field: Locator, dateTitle: string, hour: string) {
  114 |   await field.click();
  115 |   const dropdown = page.locator('.ant-picker-dropdown:not(.ant-picker-dropdown-hidden)').last();
  116 |   const cell = dropdown.locator(`td[title="${dateTitle}"]`);
  117 |   for (let i = 0; i < 24 && !(await cell.isVisible().catch(() => false)); i++) {
  118 |     await dropdown.locator('.ant-picker-header-next-btn').first().click();
  119 |   }
  120 |   await cell.click();
  121 |   await dropdown.locator('.ant-picker-time-panel-column').first()
  122 |     .locator('.ant-picker-time-panel-cell-inner')
  123 |     .filter({ hasText: new RegExp(`^${hour}$`) }).first().click();
  124 |   await page.locator('.ant-picker-dropdown:not(.ant-picker-dropdown-hidden) .ant-picker-ok button').click();
  125 | }
  126 | 
  127 | // AntD form: each field is its own .ant-form-item holding a single input. Recorded live: matching
  128 | // on form-item TEXT is ambiguous on this build ("Minimum score required" appears on two items and
  129 | // "Email" is a substring of "Email Address"), so match the <label> instead — but anchored rather
  130 | // than exact, because required labels render as "<Label>\n*" and some carry a trailing colon
  131 | // (TC-16's field is literally "Purchase Order No:", which an exact match misses).
  132 | function formItem(page: Page, label: string) {
  133 |   const escaped = label.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
  134 |   return page.locator('.ant-form-item')
  135 |     .filter({ has: page.locator('label').filter({ hasText: new RegExp(`^${escaped}\\s*:?\\s*\\*?\\s*$`) }) })
  136 |     .last();
  137 | }
  138 | 
  139 | // Recorded live: only the visible dropdown may be matched — AntD keeps previous dropdowns mounted
  140 | // with .ant-select-dropdown-hidden, and an unscoped .ant-select-item-option can hit a stale one.
  141 | function openOption(page: Page, text: string) {
  142 |   return page.locator('.ant-select-dropdown:not(.ant-select-dropdown-hidden) .ant-select-item-option')
  143 |     .filter({ hasText: text }).first();
  144 | }
  145 | 
  146 | // Recorded live: grid icon buttons carry no accessible name on this build — target the icon class.
  147 | function iconButton(scope: Locator, icon: 'edit' | 'save' | 'plus-circle') {
  148 |   return scope.locator(`button:has(.anticon-${icon})`);
  149 | }
  150 | 
  151 | // Shesha toolbar buttons (Evaluate, row edit/save pencils, Finalise Score, Sign In) do NOT respond
  152 | // to Playwright's positional click — fire the handler with a DOM click.
  153 | async function domClick(locator: Locator) {
  154 |   await expect(locator.first()).toBeVisible({ timeout: 15000 });
  155 |   await locator.first().evaluate((el: HTMLElement) => el.click());
  156 | }
  157 | 
  158 | async function loginAs(page: Page, creds: { user: string; password: string }) {
  159 |   await page.goto(APP_URL).catch(() => {});
  160 |   await page.evaluate(() => { try { localStorage.clear(); sessionStorage.clear(); } catch (e) {} });
  161 |   await page.goto(APP_URL);
  162 |   // The login form remembers the previous user — clear before typing.
  163 |   await page.getByPlaceholder('Username').fill('');
  164 |   await page.getByPlaceholder('Username').fill(creds.user);
  165 |   await page.getByPlaceholder('Password').fill(creds.password);
  166 |   await domClick(page.getByRole('button', { name: 'Sign In' }));
  167 |   await page.waitForURL(url => !url.href.includes('/login'), { timeout: 30000 });
  168 |   await page.waitForLoadState('networkidle');
  169 |   await switchToLatest(page);
  170 | }
  171 | 
  172 | async function openInbox(page: Page) {
  173 |   await page.goto(INBOX_URL);
  174 |   await page.waitForLoadState('networkidle');
  175 | }
  176 | 
  177 | // Open the target tender's workflow action from the Inbox. Matching on the Ref No pins the row to
  178 | // THIS run's tender; the action text pins it to the expected stage. Navigating to the row's href
  179 | // (rather than clicking) avoids the Workflows flyout intercepting the click.
  180 | async function openInboxItem(page: Page, actionText: string | RegExp) {
  181 |   const targetRow = page.getByRole('row')
  182 |     .filter({ hasText: tenderMatch() })
  183 |     .filter({ hasText: actionText })
  184 |     .first();
  185 |   await expect(targetRow).toBeVisible({ timeout: 30000 });
> 186 |   const rowHref = await targetRow.getByRole('link').first().getAttribute('href');
      |                                                             ^ Error: locator.getAttribute: Test timeout of 120000ms exceeded.
  187 |   await page.goto(rowHref!.startsWith('http') ? rowHref! : `${BASE}${rowHref}`);
  188 |   await page.waitForURL(/workflow-action/, { timeout: 30000 });
  189 | }
  190 | 
  191 | // The QA app's dynamic pages load slowly and variably.
  192 | async function expectOnPage(page: Page, pageName: string) {
  193 |   await expect(page.getByText(pageName, { exact: false }).first()).toBeVisible({ timeout: 30000 });
  194 | }
  195 | 
  196 | // Tick the checkbox inside the innermost block that carries the given confirmation text. The app's
  197 | // confirmation checkboxes have no accessible name (and the copy contains typos), so match a safe
  198 | // substring of the surrounding text.
  199 | async function checkConfirmation(page: Page, text: string | RegExp) {
  200 |   await page.locator('div')
  201 |     .filter({ hasText: text })
  202 |     .filter({ has: page.getByRole('checkbox') })
  203 |     .last()
  204 |     .getByRole('checkbox')
  205 |     .check();
  206 | }
  207 | 
  208 | // Click a workflow action ONCE, then wait for the page to advance — never re-click. Re-clicking on
  209 | // this slow app fires the server-side action repeatedly (on PD that created duplicate evaluation
  210 | // rows). A real user clicks once; if the click is genuinely swallowed this fails loudly instead of
  211 | // silently corrupting data.
  212 | async function clickOnceAndAwait(action: Locator, hasAdvanced: () => Promise<boolean>, label: string) {
  213 |   await action.click();
  214 |   await expect(async () => {
  215 |     if (await hasAdvanced()) return;
  216 |     throw new Error(`still on ${label} after a single click`);
  217 |   }).toPass({ timeout: 90000 });
  218 | }
  219 | 
  220 | // Capture one manual supplier response. The document table REORDERS after each upload, so
  221 | // attachments are targeted by their exact Document-Name cell, never by row position.
  222 | async function addSupplierResponse(page: Page, resp: { name: string; method: string; price: string }) {
  223 |   // Idempotent: skip a supplier already captured so a retry can't create a duplicate response.
  224 |   if (await page.getByRole('cell', { name: resp.name, exact: true }).first().isVisible().catch(() => false)) return;
  225 |   await page.getByRole('button', { name: /Add New Response/ }).click();
  226 |   const dialog = page.locator('.ant-modal-content');
  227 |   await expect(dialog.getByText('Add Supplier Response')).toBeVisible({ timeout: 15000 });
  228 | 
  229 |   await dialog.locator('.ant-select-selector').nth(0).click();
  230 |   await openOption(page, resp.name).click();
  231 |   await dialog.locator('.ant-select-selector').nth(1).click();
  232 |   await openOption(page, resp.method).click();
  233 | 
  234 |   await dialog.locator('.ant-input-number-input').fill(resp.price);
  235 | 
  236 |   for (const doc of MANDATORY_RESPONSE_DOCS) {
  237 |     const row = dialog.getByRole('row').filter({ has: page.getByRole('cell', { name: doc, exact: true }) });
  238 |     await uploadFile(page, row.getByRole('button', { name: /press to upload/i }), PDF_FIXTURE);
  239 |     await expect(row.getByText('pdf-test.pdf')).toBeVisible({ timeout: 15000 });
  240 |   }
  241 | 
  242 |   const dlgSubmit = dialog.getByRole('button', { name: 'Submit', exact: true });
  243 |   await expect(dlgSubmit).toBeEnabled({ timeout: 15000 });
  244 |   await dlgSubmit.click();
  245 |   await expect(dialog).toBeHidden({ timeout: 15000 });
  246 | }
  247 | 
  248 | // EC DEDEA's "Supplier compliance" dialog. Happy path = everything compliant. NOTE the build
  249 | // delta: Finalise Compliance stays disabled until EVERY document row's "Is Compliant?" checkbox is
  250 | // ticked (including non-mandatory rows with no upload), on top of the checklist N/A answers,
  251 | // Compliance status = Compliant and the dialog confirmation.
  252 | // Recorded live 2026-07-27: the dialog holds 5 checklist items (Yes/No/N/A), one "Is Compliant?"
  253 | // checkbox per document row (4 rows: RFQ Document, TAX Clearance Cert, Test DOC, Cert), the
  254 | // Compliant / Non Compliant status radios, and a final confirmation checkbox — 5 checkboxes total.
  255 | // ORDER AND PACING MATTER: each control must be a separate real user action. Ticking them in a
  256 | // batch leaves the DOM checked but the form model stale, and Finalise then fails with "A comment is
  257 | // required when the document is not marked as compliant" and wedges the dialog.
  258 | async function finaliseOpenComplianceDialog(page: Page) {
  259 |   const dlg = page.locator('.ant-modal-content');
  260 |   await expect(dlg.getByText('Supplier compliance')).toBeVisible({ timeout: 15000 });
  261 | 
  262 |   // Checklist loads asynchronously — wait for the radios or the N/A loop races to zero.
  263 |   const nas = dlg.getByRole('radio', { name: 'N/A' });
  264 |   await expect(nas.first()).toBeVisible({ timeout: 15000 });
  265 |   const naCount = await nas.count();
  266 |   for (let j = 0; j < naCount; j++) await nas.nth(j).check();
  267 | 
  268 |   // EC DEDEA delta: EVERY document row's "Is Compliant?" box must be ticked — including the
  269 |   // non-mandatory Test DOC / Cert rows that carry no upload — or Finalise stays disabled.
  270 |   // They are all the dialog's checkboxes except the last (the confirmation).
  271 |   const boxes = dlg.getByRole('checkbox');
  272 |   await expect(boxes.first()).toBeVisible({ timeout: 15000 });
  273 |   const boxCount = await boxes.count();
  274 |   for (let j = 0; j < boxCount - 1; j++) await boxes.nth(j).check();
  275 | 
  276 |   await dlg.getByRole('radio', { name: 'Compliant', exact: true }).check();
  277 |   await boxes.nth(boxCount - 1).check();
  278 | 
  279 |   const finalise = dlg.getByRole('button', { name: 'Finalise Compliance' });
  280 |   await expect(finalise).toBeEnabled({ timeout: 15000 });
  281 |   await finalise.click();
  282 |   // The modal takes a beat to unmount and its wrap intercepts pointer events while it does, so the
  283 |   // next row's edit link is unclickable until this resolves.
  284 |   await expect(dlg).toBeHidden({ timeout: 30000 });
  285 | }
  286 | 
```