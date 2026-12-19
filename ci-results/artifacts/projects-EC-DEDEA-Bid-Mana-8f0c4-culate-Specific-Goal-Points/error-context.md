# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: projects/EC-DEDEA-Bid-Management/test-plans/tender-process/ecdedea-tender-process.spec.ts >> ECDEDEA-TP — EC DEDEA Bid Management (Tender Process) >> TC-06: Calculate Specific Goal Points
- Location: projects/EC-DEDEA-Bid-Management/test-plans/tender-process/ecdedea-tender-process.spec.ts:549:3

# Error details

```
Test timeout of 180000ms exceeded.
```

```
Error: locator.getAttribute: Test timeout of 180000ms exceeded.
Call log:
  - waiting for getByRole('row').filter({ hasText: 'ECDEDEA Automated Tender' }).filter({ hasText: 'Calculate Specific Goal Points' }).first().getByRole('link').first()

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
                  - text: Tumisang Modula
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
                  - listitem [ref=f2e207]: 1-10 of 112 items
                  - listitem "Previous Page" [ref=f2e208]:
                    - button [disabled] [ref=f2e209]:
                      - img "left" [ref=f2e210]
                  - listitem "1" [ref=f2e213] [cursor=pointer]
                  - listitem "2" [ref=f2e215] [cursor=pointer]
                  - listitem "3" [ref=f2e217] [cursor=pointer]
                  - listitem "Next 3 Pages" [ref=f2e219] [cursor=pointer]:
                    - generic [ref=f2e221]:
                      - img "double-right" [ref=f2e222]
                      - generic [ref=f2e225]: •••
                  - listitem "12" [ref=f2e226] [cursor=pointer]
                  - listitem "Next Page" [ref=f2e228] [cursor=pointer]:
                    - button [ref=f2e229]:
                      - img "right" [ref=f2e230]
                  - listitem [ref=f2e233]:
                    - generic "Page Size" [ref=f2e234] [cursor=pointer]:
                      - generic [ref=f2e235]:
                        - combobox "Page Size" [ref=f2e237]
                        - generic "10 / page" [ref=f2e238]
                - button [ref=f2e244] [cursor=pointer]:
                  - img "reload" [ref=f2e246]
            - button "download Export" [ref=f2e256] [cursor=pointer]:
              - img "download" [ref=f2e258]
              - generic [ref=f2e261]: Export
            - table [ref=f2e271]:
              - row [ref=f2e272]:
                - columnheader [ref=f2e273]
                - columnheader "Ref No" [ref=f2e274] [cursor=pointer]:
                  - text: Ref No
                  - separator [ref=f2e275]
                - columnheader "Initiator" [ref=f2e276] [cursor=pointer]:
                  - text: Initiator
                  - separator [ref=f2e277]
                - columnheader "Type" [ref=f2e278] [cursor=pointer]:
                  - text: Type
                  - separator [ref=f2e279]
                - columnheader "Name" [ref=f2e280] [cursor=pointer]:
                  - text: Name
                  - separator [ref=f2e281]
                - columnheader "Action Required" [ref=f2e282] [cursor=pointer]:
                  - text: Action Required
                  - separator [ref=f2e283]
                - columnheader "Received Date" [ref=f2e284] [cursor=pointer]:
                  - text: Received Date
                  - separator [ref=f2e285]
                - columnheader "Target Date" [ref=f2e286] [cursor=pointer]:
                  - text: Target Date
                  - separator [ref=f2e287]
                - columnheader "Status" [ref=f2e288] [cursor=pointer]:
                  - text: Status
                  - separator [ref=f2e289]
                - columnheader "Period In Possession" [ref=f2e290] [cursor=pointer]:
                  - text: Period In Possession
                  - separator [ref=f2e291]
              - rowgroup [ref=f2e292]:
                - row [ref=f2e293]:
                  - cell [ref=f2e294]:
                    - img "search" [ref=f2e296] [cursor=pointer]
                  - cell "REF2026-1365" [ref=f2e299]
                  - cell "Maanda-awe Mamathuntsha" [ref=f2e300]
                  - cell "Tender Process" [ref=f2e301]
                  - cell "Tender REF2026-1365 - ECDEDEA Automated Tender run-mxreur6k - 90/10" [ref=f2e302]
                  - cell "Consolidate Responses" [ref=f2e303]
                  - cell "17/12/2026" [ref=f2e304]
                  - cell [ref=f2e310]
                  - cell "Advertised" [ref=f2e314]
                  - cell "1 day(s) ago" [ref=f2e315]
                - row [ref=f2e316]:
                  - cell [ref=f2e317]:
                    - img "search" [ref=f2e319] [cursor=pointer]
                  - cell "REF2026-1167" [ref=f2e322]
                  - cell "Maanda-awe Mamathuntsha" [ref=f2e323]
                  - cell "Tender Process" [ref=f2e324]
                  - cell "Tender REF2026-1167 - ECDEDEA Automated Tender run-mxhillse - 90/10" [ref=f2e325]
                  - cell "Calculate Specific Goal Points" [ref=f2e326]
                  - cell "10/12/2026" [ref=f2e327]
                  - cell [ref=f2e333]
                  - cell "Evaluation In Progress" [ref=f2e337]
                  - cell "8 day(s) ago" [ref=f2e338]
                - row [ref=f2e339]:
                  - cell [ref=f2e340]:
                    - img "search" [ref=f2e342] [cursor=pointer]
                  - cell "REF2026-1162" [ref=f2e345]
                  - cell "Maanda-awe Mamathuntsha" [ref=f2e346]
                  - cell "Tender Process" [ref=f2e347]
                  - cell "Tender REF2026-1162 - ECDEDEA Automated Tender run-mxhig2sr - 90/10" [ref=f2e348]
                  - cell "Calculate Specific Goal Points" [ref=f2e349]
                  - cell "10/12/2026" [ref=f2e350]
                  - cell [ref=f2e356]
                  - cell "Evaluation In Progress" [ref=f2e360]
                  - cell "8 day(s) ago" [ref=f2e361]
                - row [ref=f2e362]:
                  - cell [ref=f2e363]:
                    - img "search" [ref=f2e365] [cursor=pointer]
                  - cell "REF2026-0994" [ref=f2e368]
                  - cell "Maanda-awe Mamathuntsha" [ref=f2e369]
                  - cell "Tender Process" [ref=f2e370]
                  - cell "Tender REF2026-0994 - ECDEDEA Automated Tender run-mxh7vir2 - 90/10" [ref=f2e371]
                  - cell "Consolidate Responses" [ref=f2e372]
                  - cell "10/12/2026" [ref=f2e373]
                  - cell [ref=f2e379]
                  - cell "Advertised" [ref=f2e383]
                  - cell "8 day(s) ago" [ref=f2e384]
                - row [ref=f2e385]:
                  - cell [ref=f2e386]:
                    - img "search" [ref=f2e388] [cursor=pointer]
                  - cell "REF2026-0933" [ref=f2e391]
                  - cell "Maanda-awe Mamathuntsha" [ref=f2e392]
                  - cell "Tender Process" [ref=f2e393]
                  - cell "Tender REF2026-0933 - ECDEDEA Automated Tender run-mxee2cam - 90/10" [ref=f2e394]
                  - cell "Capture Order Details" [ref=f2e395]
                  - cell "09/12/2026" [ref=f2e396]
                  - cell [ref=f2e402]
                  - cell "Awarded" [ref=f2e406]
                  - cell "9 day(s) ago" [ref=f2e407]
                - row [ref=f2e408]:
                  - cell [ref=f2e409]:
                    - img "search" [ref=f2e411] [cursor=pointer]
                  - cell "REF2026-0912" [ref=f2e414]
                  - cell "Maanda-awe Mamathuntsha" [ref=f2e415]
                  - cell "Tender Process" [ref=f2e416]
                  - cell "Tender REF2026-0912 - ECDEDEA Automated Tender run-mxeddx7f - 90/10" [ref=f2e417]
                  - cell "Capture Order Details" [ref=f2e418]
                  - cell "09/12/2026" [ref=f2e419]
                  - cell [ref=f2e425]
                  - cell "Awarded" [ref=f2e429]
                  - cell "9 day(s) ago" [ref=f2e430]
                - row [ref=f2e431]:
                  - cell [ref=f2e432]:
                    - img "search" [ref=f2e434] [cursor=pointer]
                  - cell "REF2026-0924" [ref=f2e437]
                  - cell "Maanda-awe Mamathuntsha" [ref=f2e438]
                  - cell "Tender Process" [ref=f2e439]
                  - cell "Tender REF2026-0924 - ECDEDEA Automated Tender run-mxeds3nu - 90/10" [ref=f2e440]
                  - cell "Capture Order Details" [ref=f2e441]
                  - cell "08/12/2026" [ref=f2e442]
                  - cell [ref=f2e448]
                  - cell "Awarded" [ref=f2e452]
                  - cell "10 day(s) ago" [ref=f2e453]
                - row [ref=f2e454]:
                  - cell [ref=f2e455]:
                    - img "search" [ref=f2e457] [cursor=pointer]
                  - cell "REF2026-0861" [ref=f2e460]
                  - cell "Maanda-awe Mamathuntsha" [ref=f2e461]
                  - cell "Tender Process" [ref=f2e462]
                  - cell "Tender REF2026-0861 - ECDEDEA Automated Tender run-mxecd36u - 90/10" [ref=f2e463]
                  - cell "Consolidate Responses" [ref=f2e464]
                  - cell "08/12/2026" [ref=f2e465]
                  - cell [ref=f2e471]
                  - cell "Advertised" [ref=f2e475]
                  - cell "10 day(s) ago" [ref=f2e476]
                - row [ref=f2e477]:
                  - cell [ref=f2e478]:
                    - img "search" [ref=f2e480] [cursor=pointer]
                  - cell "REF2026-0900" [ref=f2e483]
                  - cell "Maanda-awe Mamathuntsha" [ref=f2e484]
                  - cell "Tender Process" [ref=f2e485]
                  - cell "Tender REF2026-0900 - ECDEDEA Automated Tender run-mxed1pem - 90/10" [ref=f2e486]
                  - cell "Verify Compliance" [ref=f2e487]
                  - cell "08/12/2026" [ref=f2e488]
                  - cell [ref=f2e494]
                  - cell "Evaluation In Progress" [ref=f2e498]
                  - cell "10 day(s) ago" [ref=f2e499]
                - row [ref=f2e500]:
                  - cell [ref=f2e501]:
                    - img "search" [ref=f2e503] [cursor=pointer]
                  - cell "REF2026-0880" [ref=f2e506]
                  - cell "Maanda-awe Mamathuntsha" [ref=f2e507]
                  - cell "Tender Process" [ref=f2e508]
                  - cell "Tender REF2026-0880 - ECDEDEA Automated Tender run-mxecnoeu - 90/10" [ref=f2e509]
                  - cell "Consolidate Responses" [ref=f2e510]
                  - cell "08/12/2026" [ref=f2e511]
                  - cell [ref=f2e517]
                  - cell "Advertised" [ref=f2e521]
                  - cell "10 day(s) ago" [ref=f2e522]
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
      |                                                             ^ Error: locator.getAttribute: Test timeout of 180000ms exceeded.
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