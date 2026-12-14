# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: projects/dispatch/test-plans/administrative-functions/crews.spec.ts >> ADMIN-2.13 — Crews >> TC-08: Save edit in details view
- Location: projects/dispatch/test-plans/administrative-functions/crews.spec.ts:172:3

# Error details

```
TimeoutError: locator.click: Timeout 8000ms exceeded.
Call log:
  - waiting for locator('.ant-select-dropdown:not(.ant-select-dropdown-hidden)').first().locator('.ant-select-item-option:not(.ant-select-item-option-selected)').first()

```

# Page snapshot

```yaml
- generic [ref=f1e1]:
  - generic [ref=f1e4]:
    - complementary [ref=f1e5]:
      - menu [ref=f1e9]:
        - menuitem "alert Dispatcher" [ref=f1e10] [cursor=pointer]:
          - img "alert" [ref=f1e11]
          - generic [ref=f1e14]: Dispatcher
        - menuitem "tool Administration" [ref=f1e15] [cursor=pointer]:
          - img "tool" [ref=f1e16]
          - generic [ref=f1e19]: Administration
        - menuitem "setting Configurations" [ref=f1e20] [cursor=pointer]:
          - img "setting" [ref=f1e21]
          - generic [ref=f1e24]: Configurations
      - img "menu-unfold" [ref=f1e27] [cursor=pointer]
    - generic [ref=f1e30]:
      - banner [ref=f1e31]:
        - generic [ref=f1e37]:
          - generic [ref=f1e39]:
            - button [ref=f1e40] [cursor=pointer]:
              - img "edit" [ref=f1e41]
            - paragraph [ref=f1e44] [cursor=pointer]: Shesha/header v48
            - generic [ref=f1e45]:
              - generic [ref=f1e46]: Live
              - img "close" [ref=f1e47] [cursor=pointer]
          - generic [ref=f1e58]:
            - link [ref=f1e64] [cursor=pointer]:
              - /url: ""
            - generic [ref=f1e76]:
              - generic [ref=f1e84]:
                - strong [ref=f1e89]: Offline
                - button "login Login" [ref=f1e90] [cursor=pointer]:
                  - img "login" [ref=f1e92]
                  - generic [ref=f1e95]: Login
              - generic [ref=f1e96]:
                - generic [ref=f1e98]:
                  - generic [ref=f1e99]: Live Mode
                  - switch "Switch to Edit mode" [ref=f1e101] [cursor=pointer]
                - generic "Click to change view mode" [ref=f1e105] [cursor=pointer]:
                  - img "block" [ref=f1e106]
                  - generic [ref=f1e109]: Live
              - generic [ref=f1e111]:
                - generic [ref=f1e112] [cursor=pointer]:
                  - text: admin admin
                  - img "down" [ref=f1e113]
                - img "user" [ref=f1e117]
      - main [ref=f1e120]:
        - generic [ref=f1e126]:
          - generic [ref=f1e128]:
            - button [ref=f1e129] [cursor=pointer]:
              - img "edit" [ref=f1e130]
            - paragraph [ref=f1e133] [cursor=pointer]: Boxfusion.Ems/EMSDispatchTeam-Details-View v12
            - generic [ref=f1e134]:
              - generic [ref=f1e135]: Live
              - img "close" [ref=f1e136] [cursor=pointer]
          - generic [ref=f1e147]:
            - generic [ref=f1e148]: "Crew Number: 139_12april2023day x"
            - generic [ref=f1e161]:
              - link "arrow-left Back" [ref=f1e163] [cursor=pointer]:
                - /url: /dynamic/Boxfusion.Ems/EmsDispatchTeam-Table
                - img "arrow-left" [ref=f1e165]
                - generic [ref=f1e168]: Back
              - button "close Cancel Form Edit" [ref=f1e170] [cursor=pointer]:
                - img "close" [ref=f1e172]
                - generic [ref=f1e175]: Cancel Form Edit
              - button "check Save" [ref=f1e177] [cursor=pointer]:
                - img "check" [ref=f1e179]
                - generic [ref=f1e182]: Save
            - generic [ref=f1e186]:
              - generic [ref=f1e187]:
                - img "right" [ref=f1e189] [cursor=pointer]
                - generic [ref=f1e192]: Crew Details
              - generic [ref=f1e196]:
                - generic [ref=f1e198]:
                  - generic "Crew Station" [ref=f1e200]:
                    - text: Crew Station
                    - generic [ref=f1e201]: "*"
                    - text: ":"
                  - generic [ref=f1e206]:
                    - combobox [ref=f1e208]
                    - generic "Alexanderbay EMS Station" [ref=f1e209]
                - generic [ref=f1e215]:
                  - generic "Crew Number" [ref=f1e217]:
                    - text: Crew Number
                    - generic [ref=f1e218]: "*"
                    - text: ":"
                  - textbox [ref=f1e223]: 139_12april2023day x
                - generic [ref=f1e225]:
                  - generic "Crew Members" [ref=f1e227]:
                    - text: Crew Members
                    - generic [ref=f1e228]: "*"
                    - text: ":"
                  - generic [ref=f1e234]:
                    - generic "Tania Test" [ref=f1e236]
                    - generic "res smith" [ref=f1e243]
                    - generic "Ax Smith" [ref=f1e250]
                    - generic "Lorraine Bale" [ref=f1e257]
                    - generic "Simmy Mahlalele" [ref=f1e264]
                    - combobox [ref=f1e272]
                - text: ":"
                - generic [ref=f1e280]:
                  - generic "Crew Skill Type" [ref=f1e282]:
                    - text: Crew Skill Type
                    - generic [ref=f1e283]: "*"
                    - text: ":"
                  - generic [ref=f1e289]:
                    - generic "BasicAmbulanceAssistants" [ref=f1e291]
                    - generic "AmbulanceEmergencyAssistants" [ref=f1e298]
                    - combobox [expanded] [active] [ref=f1e306]:
                      - listbox:
                        - option "BasicAmbulanceAssistants" [selected]: "1"
  - alert [ref=f1e311]
```

# Test source

```ts
  1   | // AUTO-RECORDED from test-plans/administrative-functions/crews.md
  2   | // Source: Azure DevOps test plan #65099, suite #65141 (2.13 Crews)
  3   | // The .md plan is canonical. AI-repair will patch failing lines in this file.
  4   | //
  5   | // Selectors recorded live against NC Dispatch QA on 2026-06-25. Crews is a form-dialog grid: rows have
  6   | // only a magnifying-glass link to /EMSDispatchTeam-Details-View?id=… (NO row edit-pencil), so the
  7   | // "edit from index" view is reached by the details URL + &mode=edit. Details/edit actions are
  8   | // .sha-toolbar-btn (Back/Edit/Save/Cancel Form Edit) in #modalContainerId. Grid is large + slow.
  9   | 
  10  | import { test, expect, Page, Locator } from '@playwright/test';
  11  | 
  12  | const BASE = 'https://ncdoh-dispatcher-adminportal-qa.shesha.app';
  13  | const APP_URL = `${BASE}/login`;
  14  | const GRID = `${BASE}/dynamic/Boxfusion.Ems/EmsDispatchTeam-Table`;
  15  | const ADMIN = { user: 'Admin', password: '123qwe' };
  16  | const DETAILS = 'a[href*="EMSDispatchTeam-Details-View"]';
  17  | 
  18  | async function login(page: Page) {
  19  |   await page.goto(APP_URL);
  20  |   // The login page occasionally renders blank on first paint — reload once if the form isn't there.
  21  |   const user = page.getByPlaceholder('Username');
  22  |   try {
  23  |     await expect(user).toBeVisible({ timeout: 15000 });
  24  |   } catch {
  25  |     await page.reload();
  26  |     await expect(user).toBeVisible({ timeout: 20000 });
  27  |   }
  28  |   await user.fill(ADMIN.user);
  29  |   await page.getByPlaceholder('Password').fill(ADMIN.password);
  30  |   await page.getByRole('button', { name: 'Sign In' }).click();
  31  |   await page.waitForURL((url) => !url.href.includes('/login'), { timeout: 30000 });
  32  | }
  33  | 
  34  | async function gotoGrid(page: Page) {
  35  |   // The Crews grid is very large (~13k rows) and intermittently slow / fails to render under load —
  36  |   // reload once and wait for the detail links (which only exist once rows have loaded).
  37  |   await page.goto(GRID);
  38  |   const firstDetail = page.locator(DETAILS).first();
  39  |   try {
  40  |     await expect(page.getByRole('table')).toBeVisible({ timeout: 30000 });
  41  |     await expect(firstDetail).toBeVisible({ timeout: 30000 });
  42  |   } catch {
  43  |     await page.reload();
  44  |     await expect(page.getByRole('table')).toBeVisible({ timeout: 45000 });
  45  |     await expect(firstDetail).toBeVisible({ timeout: 45000 });
  46  |   }
  47  | }
  48  | 
  49  | async function searchGrid(page: Page, term: string) {
  50  |   const box = page.getByRole('textbox').first();
  51  |   await box.click();
  52  |   await box.fill(term);
  53  |   await box.press('Enter'); // trigger the search both ways — the heavy grid can miss the button click
  54  |   await page.getByRole('button', { name: 'search' }).click();
  55  |   await page.waitForTimeout(2000);
  56  | }
  57  | 
  58  | function detailView(page: Page): Locator {
  59  |   return page.locator('#modalContainerId');
  60  | }
  61  | function toolBtn(page: Page, label: RegExp): Locator {
  62  |   return page.locator('#modalContainerId .sha-toolbar-btn').filter({ hasText: label });
  63  | }
  64  | // Crew Number — the only free-text input on the crew edit form.
  65  | function crewNumberField(page: Page): Locator {
  66  |   return detailView(page).locator('input.ant-input:not([disabled])').first();
  67  | }
  68  | 
  69  | // The crew edit form does NOT pre-populate Crew Members / Crew Skill Type, so Save fails "required"
  70  | // unless they're re-supplied. Pick the first option of the *visible* select for a given label
  71  | // (Crew Skill Type renders a hidden + a visible variant — match the visible one).
  72  | async function pickFirstVisible(page: Page, label: string) {
  73  |   const item = detailView(page)
  74  |     .locator('.ant-form-item')
  75  |     .filter({ hasText: label })
  76  |     .filter({ has: page.locator('.ant-select-selector:visible') })
  77  |     .first();
  78  |   await item.locator('.ant-select-selector').click();
  79  |   const dd = page.locator('.ant-select-dropdown:not(.ant-select-dropdown-hidden)').first();
  80  |   await dd.waitFor({ state: 'visible', timeout: 10000 });
  81  |   await page.waitForTimeout(400);
  82  |   // Click the first UNSELECTED option — for the Crew Members multi-select this adds a member without
  83  |   // toggling off the already-selected one; for the single-select Crew Skill Type it just picks one.
  84  |   await dd.locator('.ant-select-item-option:not(.ant-select-item-option-selected)').first()
> 85  |     .click({ timeout: 8000 });
      |      ^ TimeoutError: locator.click: Timeout 8000ms exceeded.
  86  |   // Multi-selects keep the dropdown open — close it (Esc only closes the dropdown on a page form,
  87  |   // not the view) so the next field's selector isn't covered by the overlay.
  88  |   await page.keyboard.press('Escape');
  89  | }
  90  | // No row edit-pencil on this grid — reach a crew's edit view via the details URL + mode=edit.
  91  | async function gotoFirstEditView(page: Page) {
  92  |   const href = await page.locator(DETAILS).first().getAttribute('href');
  93  |   await page.goto(`${BASE}${href}${href!.includes('?') ? '&' : '?'}mode=edit`);
  94  |   await expect(page).toHaveURL(/mode=edit/);
  95  | }
  96  | 
  97  | test.describe('ADMIN-2.13 — Crews', () => {
  98  | 
  99  |   test('TC-01: Log in to NC Dispatch', async ({ page }) => {
  100 |     await login(page);
  101 |     await expect(page).not.toHaveURL(/\/login/i);
  102 |   });
  103 | 
  104 |   // ADO Test Case #65881: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65881
  105 |   test('TC-02: Search for a crew', async ({ page }) => {
  106 |     test.setTimeout(60_000);
  107 |     await login(page);
  108 |     await gotoGrid(page);
  109 |     await expect(page.getByRole('table')).toBeVisible();
  110 |     await searchGrid(page, 'QA-CREW');
  111 |     // Heavy grid — the filtered query can take a while to return; poll generously.
  112 |     await expect(page.getByRole('cell', { name: /QA-CREW/ }).first()).toBeVisible({ timeout: 45000 });
  113 |   });
  114 | 
  115 |   // ADO Test Case #65882: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65882
  116 |   test('TC-03: Open Add Crew dialog', async ({ page }) => {
  117 |     test.setTimeout(60_000);
  118 |     await login(page);
  119 |     await gotoGrid(page);
  120 |     await page.getByRole('button', { name: /Add New/ }).click();
  121 |     await expect(page.locator('.ant-modal-content')).toBeVisible({ timeout: 15000 });
  122 |     await expect(page.getByText('Add New Crew')).toBeVisible();
  123 |   });
  124 | 
  125 |   // ADO Test Case #65883: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65883
  126 |   test('TC-04: Export crews', async ({ page }) => {
  127 |     test.setTimeout(60_000);
  128 |     await login(page);
  129 |     await gotoGrid(page);
  130 |     const [download] = await Promise.all([
  131 |       page.waitForEvent('download', { timeout: 20000 }),
  132 |       page.getByRole('button', { name: /Export/ }).click(),
  133 |     ]);
  134 |     expect(download.suggestedFilename()).toBeTruthy();
  135 |   });
  136 | 
  137 |   // ADO Test Case #65884: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65884
  138 |   test('TC-05: View crew details', async ({ page }) => {
  139 |     test.setTimeout(60_000);
  140 |     await login(page);
  141 |     await gotoGrid(page);
  142 |     await page.locator(DETAILS).first().click();
  143 |     await expect(page).toHaveURL(/EMSDispatchTeam-Details-View/);
  144 |     await expect(toolBtn(page, /^Edit$/)).toBeVisible({ timeout: 15000 });
  145 |   });
  146 | 
  147 |   // ADO Test Case #65885: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65885
  148 |   test('TC-06: Edit crew from details view', async ({ page }) => {
  149 |     test.setTimeout(60_000);
  150 |     await login(page);
  151 |     await gotoGrid(page);
  152 |     await page.locator(DETAILS).first().click();
  153 |     await toolBtn(page, /^Edit$/).click();
  154 |     await expect(toolBtn(page, /^Save$/)).toBeVisible({ timeout: 15000 });
  155 |     await expect(toolBtn(page, /^Cancel Form Edit$/)).toBeVisible();
  156 |   });
  157 | 
  158 |   // ADO Test Case #65886: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65886
  159 |   test('TC-07: Cancel edit in details view', async ({ page }) => {
  160 |     test.setTimeout(60_000);
  161 |     await login(page);
  162 |     await gotoGrid(page);
  163 |     await page.locator(DETAILS).first().click();
  164 |     await toolBtn(page, /^Edit$/).click();
  165 |     await expect(toolBtn(page, /^Cancel Form Edit$/)).toBeVisible({ timeout: 15000 });
  166 |     await toolBtn(page, /^Cancel Form Edit$/).click();
  167 |     await expect(toolBtn(page, /^Edit$/)).toBeVisible({ timeout: 15000 });
  168 |     await expect(toolBtn(page, /^Save$/)).toHaveCount(0);
  169 |   });
  170 | 
  171 |   // ADO Test Case #65887: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65887
  172 |   test('TC-08: Save edit in details view', async ({ page }) => {
  173 |     test.setTimeout(60_000);
  174 |     await login(page);
  175 |     await gotoGrid(page);
  176 |     await page.locator(DETAILS).first().click();
  177 |     await toolBtn(page, /^Edit$/).click();
  178 |     await expect(toolBtn(page, /^Save$/)).toBeVisible({ timeout: 15000 });
  179 |     // STEP: MODIFY Crew Number; re-supply Crew Members + Crew Skill Type (edit form doesn't prefill them)
  180 |     const num = crewNumberField(page);
  181 |     // Bounded toggle (not an unbounded append): appending each run eventually overflows the
  182 |     // field's server-side length limit → UpdateCrew 500. Oscillate a ' x' suffix instead.
  183 |     const _cur = await num.inputValue();
  184 |     await num.fill(_cur.endsWith(' x') ? _cur.slice(0, -2) : _cur + ' x');
  185 |     await pickFirstVisible(page, 'Crew Members');
```