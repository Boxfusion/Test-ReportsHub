# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: projects/dispatch/test-plans/administrative-functions/stations.spec.ts >> ADMIN-2.10 — Stations >> TC-10: Save edit in details view
- Location: projects/dispatch/test-plans/administrative-functions/stations.spec.ts:159:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: locator('#modalContainerId .sha-toolbar-btn').filter({ hasText: /^Edit$/ })
Expected: visible
Timeout: 20000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" locator('#modalContainerId .sha-toolbar-btn').filter({ hasText: /^Edit$/ }) with timeout 20000ms
  - waiting for locator('#modalContainerId .sha-toolbar-btn').filter({ hasText: /^Edit$/ })

```

```yaml
- complementary:
  - menu:
    - menuitem "alert Dispatcher":
      - img "alert"
      - text: Dispatcher
    - menuitem "tool Administration":
      - img "tool"
      - text: Administration
    - menuitem "setting Configurations":
      - img "setting"
      - text: Configurations
  - img "menu-unfold"
- banner:
  - button "edit":
    - img "edit"
  - paragraph: Shesha/header v48
  - text: Live
  - img "close"
  - link:
    - /url: ""
    - img
  - strong: Offline
  - button "login Login":
    - img "login"
    - text: Login
  - text: Live Mode
  - switch "Switch to Edit mode"
  - img "block"
  - text: Live admin admin
  - img "down"
  - img "user"
- main:
  - button "edit":
    - img "edit"
  - paragraph: Boxfusion.Dispatcher/dispatch-base-details v6
  - text: Live
  - img "close"
  - text: "Station Name:"
  - link "arrow-left Back":
    - /url: /dynamic/Boxfusion.Dispatcher/dispatch-base
    - img "arrow-left"
    - text: Back
  - button "close Cancel Form Edit":
    - img "close"
    - text: Cancel Form Edit
  - button "check Save":
    - img "check"
    - text: Save
  - img "right"
  - text: "Station Details Station Name * :"
  - textbox
  - alert: This field is required
  - text: "Region * :"
  - combobox
  - text: "Z F Mgcawu Contact Number :"
  - textbox
  - separator
  - button "edit":
    - img "edit"
  - paragraph: Boxfusion.Dispatcher/address-details-sub-form v5
  - text: Live
  - img "close"
  - img "right"
  - text: "Address Address :"
  - img "search"
  - textbox "Search places"
  - text: "Latitude : Longitude :"
- alert
```

# Test source

```ts
  75  |     await expect(page.getByRole('table')).toBeVisible();
  76  |     await expect(page.locator(DETAILS).first()).toBeVisible({ timeout: 15000 });
  77  |   });
  78  | 
  79  |   // ADO Test Case #65842: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65842
  80  |   test('TC-03: Search for a station', async ({ page }) => {
  81  |     test.setTimeout(60_000);
  82  |     await login(page);
  83  |     await gotoGrid(page);
  84  |     await expect(page.getByRole('table')).toBeVisible();
  85  |     await searchGrid(page, 'EMS');
  86  |     await expect(page.getByRole('cell', { name: /EMS/ }).first()).toBeVisible({ timeout: 15000 });
  87  |   });
  88  | 
  89  |   // ADO Test Case #65843: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65843
  90  |   test('TC-04: Add new station (open dialog)', async ({ page }) => {
  91  |     test.setTimeout(60_000);
  92  |     await login(page);
  93  |     await gotoGrid(page);
  94  |     await page.getByRole('button', { name: /Add New/ }).click();
  95  |     await expect(page.locator('.ant-modal-content')).toBeVisible({ timeout: 15000 });
  96  |     await expect(page.getByText('Add New Station')).toBeVisible();
  97  |   });
  98  | 
  99  |   // ADO Test Case #65844: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65844
  100 |   test('TC-05: Export stations', async ({ page }) => {
  101 |     test.setTimeout(60_000);
  102 |     await login(page);
  103 |     await gotoGrid(page);
  104 |     const [download] = await Promise.all([
  105 |       page.waitForEvent('download', { timeout: 20000 }),
  106 |       page.getByRole('button', { name: /Export/ }).click(),
  107 |     ]);
  108 |     expect(download.suggestedFilename()).toBeTruthy();
  109 |   });
  110 | 
  111 |   // ADO Test Case #65845: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65845
  112 |   test('TC-06: View station details', async ({ page }) => {
  113 |     test.setTimeout(60_000);
  114 |     await login(page);
  115 |     await gotoGrid(page);
  116 |     await page.locator(DETAILS).first().click();
  117 |     await expect(page).toHaveURL(/dispatch-base-details/);
  118 |     await expect(toolBtn(page, /^Edit$/)).toBeVisible({ timeout: 15000 });
  119 |   });
  120 | 
  121 |   // ADO Test Case #65846: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65846
  122 |   test('TC-07: Navigate back from details', async ({ page }) => {
  123 |     test.setTimeout(60_000);
  124 |     await login(page);
  125 |     await gotoGrid(page);
  126 |     await page.locator(DETAILS).first().click();
  127 |     const back = detailView(page).getByRole('button', { name: 'Back' })
  128 |       .or(detailView(page).getByRole('link', { name: 'Back' }));
  129 |     await expect(back).toBeVisible({ timeout: 15000 });
  130 |     await back.click();
  131 |     await expect(page.getByRole('table')).toBeVisible({ timeout: 20000 });
  132 |   });
  133 | 
  134 |   // ADO Test Case #65847: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65847
  135 |   test('TC-08: Edit station from details view', async ({ page }) => {
  136 |     test.setTimeout(60_000);
  137 |     await login(page);
  138 |     await gotoGrid(page);
  139 |     await page.locator(DETAILS).first().click();
  140 |     await toolBtn(page, /^Edit$/).click();
  141 |     await expect(toolBtn(page, /^Save$/)).toBeVisible({ timeout: 15000 });
  142 |     await expect(toolBtn(page, /^Cancel Form Edit$/)).toBeVisible();
  143 |   });
  144 | 
  145 |   // ADO Test Case #65848: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65848
  146 |   test('TC-09: Cancel edit in details view', async ({ page }) => {
  147 |     test.setTimeout(60_000);
  148 |     await login(page);
  149 |     await gotoGrid(page);
  150 |     await page.locator(DETAILS).first().click();
  151 |     await toolBtn(page, /^Edit$/).click();
  152 |     await expect(toolBtn(page, /^Cancel Form Edit$/)).toBeVisible({ timeout: 15000 });
  153 |     await toolBtn(page, /^Cancel Form Edit$/).click();
  154 |     await expect(toolBtn(page, /^Edit$/)).toBeVisible({ timeout: 15000 });
  155 |     await expect(toolBtn(page, /^Save$/)).toHaveCount(0);
  156 |   });
  157 | 
  158 |   // ADO Test Case #65849: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65849
  159 |   test('TC-10: Save edit in details view', async ({ page }) => {
  160 |     test.setTimeout(60_000);
  161 |     await login(page);
  162 |     await gotoGrid(page);
  163 |     await page.locator(DETAILS).first().click();
  164 |     await toolBtn(page, /^Edit$/).click();
  165 |     await expect(toolBtn(page, /^Save$/)).toBeVisible({ timeout: 15000 });
  166 |     // STEP: MODIFY the Station Name field
  167 |     const name = stationNameField(page);
  168 |     // Bounded toggle (not an unbounded append): appending each run eventually overflows the
  169 |     // field's server-side length limit → 500. Oscillate a ' x' suffix instead.
  170 |     const _cur = await name.inputValue();
  171 |     await name.fill(_cur.endsWith(' x') ? _cur.slice(0, -2) : _cur + ' x');
  172 |     // STEP: CLICK Save
  173 |     await toolBtn(page, /^Save$/).click();
  174 |     // ASSERT (BLOCKING) saved — returns to view mode (Edit visible again)
> 175 |     await expect(toolBtn(page, /^Edit$/)).toBeVisible({ timeout: 20000 });
      |                                           ^ Error: expect(locator).toBeVisible() failed
  176 |   });
  177 | 
  178 |   // ADO Test Case #65850: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65850
  179 |   test('TC-11: Edit station from index', async ({ page }) => {
  180 |     test.setTimeout(60_000);
  181 |     await login(page);
  182 |     await gotoGrid(page);
  183 |     await page.locator(ROW_EDIT).first().click();
  184 |     await expect(page).toHaveURL(/mode=edit/);
  185 |     await expect(toolBtn(page, /^Save$/)).toBeVisible({ timeout: 15000 });
  186 |   });
  187 | 
  188 |   // ADO Test Case #65851: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65851
  189 |   test('TC-12: Save edit from index edit view', async ({ page }) => {
  190 |     test.setTimeout(60_000);
  191 |     await login(page);
  192 |     await gotoGrid(page);
  193 |     await page.locator(ROW_EDIT).first().click();
  194 |     await expect(toolBtn(page, /^Save$/)).toBeVisible({ timeout: 15000 });
  195 |     // STEP: MODIFY the Station Name field then Save
  196 |     const name = stationNameField(page);
  197 |     // Bounded toggle (not an unbounded append): appending each run eventually overflows the
  198 |     // field's server-side length limit → 500. Oscillate a ' x' suffix instead.
  199 |     const _cur = await name.inputValue();
  200 |     await name.fill(_cur.endsWith(' x') ? _cur.slice(0, -2) : _cur + ' x');
  201 |     await toolBtn(page, /^Save$/).click();
  202 |     await expect(toolBtn(page, /^Edit$/)).toBeVisible({ timeout: 20000 });
  203 |   });
  204 | 
  205 |   // ADO Test Case #65852: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65852
  206 |   test('TC-13: Cancel edit from index edit view', async ({ page }) => {
  207 |     test.setTimeout(60_000);
  208 |     await login(page);
  209 |     await gotoGrid(page);
  210 |     await page.locator(ROW_EDIT).first().click();
  211 |     await expect(toolBtn(page, /^Cancel Form Edit$/)).toBeVisible({ timeout: 15000 });
  212 |     await toolBtn(page, /^Cancel Form Edit$/).click();
  213 |     await expect(toolBtn(page, /^Edit$/)).toBeVisible({ timeout: 15000 });
  214 |     await expect(toolBtn(page, /^Save$/)).toHaveCount(0);
  215 |   });
  216 | });
  217 | 
```