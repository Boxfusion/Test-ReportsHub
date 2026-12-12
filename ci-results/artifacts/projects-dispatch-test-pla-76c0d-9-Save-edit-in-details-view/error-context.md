# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: projects/dispatch/test-plans/administrative-functions/devices.spec.ts >> ADMIN-2.11 — Devices >> TC-09: Save edit in details view
- Location: projects/dispatch/test-plans/administrative-functions/devices.spec.ts:157:3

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
  - paragraph: Boxfusion.Dispatcher/mobile-device-details v5
  - text: Live
  - img "close"
  - text: "Device Name: Auto Test Device"
  - link "arrow-left Back":
    - /url: /dynamic/Boxfusion.Dispatcher/mobile-devices
    - img "arrow-left"
    - text: Back
  - button "close Cancel Form Edit":
    - img "close"
    - text: Cancel Form Edit
  - button "check Save":
    - img "check"
    - text: Save
  - img "right"
  - text: "Device Details Ref No : Device000045 Name * :"
  - textbox: Auto Test Device
  - text: "IMEI No * :"
  - textbox: "350123456789012"
  - text: "Model * :"
  - textbox
  - alert: This field is required
  - text: "SIM Card No * :"
  - textbox: "89370000000022099999"
  - text: "Device Operating System * :"
  - combobox
  - text: Android
- alert
```

# Test source

```ts
  73  |     await expect(page).not.toHaveURL(/\/login/i);
  74  |   });
  75  | 
  76  |   // ADO Test Case #65858: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65858
  77  |   test('TC-02: Search for a device', async ({ page }) => {
  78  |     test.setTimeout(60_000);
  79  |     await login(page);
  80  |     await gotoGrid(page);
  81  |     await expect(page.getByRole('table')).toBeVisible();
  82  |     await searchGrid(page, 'Galaxy');
  83  |     await expect(page.getByRole('cell', { name: /Galaxy/ }).first()).toBeVisible({ timeout: 15000 });
  84  |   });
  85  | 
  86  |   // ADO Test Case #65859: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65859
  87  |   test('TC-03: Open Add Device dialog', async ({ page }) => {
  88  |     test.setTimeout(60_000);
  89  |     await login(page);
  90  |     await gotoGrid(page);
  91  |     await page.getByRole('button', { name: /Add New/ }).click();
  92  |     await expect(page.locator('.ant-modal-content')).toBeVisible({ timeout: 15000 });
  93  |     await expect(page.getByText('Add New Device')).toBeVisible();
  94  |   });
  95  | 
  96  |   // ADO Test Case #65860: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65860
  97  |   test('TC-04: Export devices', async ({ page }) => {
  98  |     test.setTimeout(60_000);
  99  |     await login(page);
  100 |     await gotoGrid(page);
  101 |     // STEP: CLICK Export and ASSERT (BLOCKING) a download is produced
  102 |     const [download] = await Promise.all([
  103 |       page.waitForEvent('download', { timeout: 20000 }),
  104 |       page.getByRole('button', { name: /Export/ }).click(),
  105 |     ]);
  106 |     expect(download.suggestedFilename()).toBeTruthy();
  107 |   });
  108 | 
  109 |   // ADO Test Case #65861: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65861
  110 |   test('TC-05: View device details', async ({ page }) => {
  111 |     test.setTimeout(60_000);
  112 |     await login(page);
  113 |     await gotoGrid(page);
  114 |     await page.locator(DETAILS).first().click();
  115 |     await expect(page).toHaveURL(/mobile-device-details/);
  116 |     await expect(toolBtn(page, /^Edit$/)).toBeVisible({ timeout: 15000 });
  117 |   });
  118 | 
  119 |   // ADO Test Case #65862: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65862
  120 |   test('TC-06: Navigate back from details', async ({ page }) => {
  121 |     test.setTimeout(60_000);
  122 |     await login(page);
  123 |     await gotoGrid(page);
  124 |     await page.locator(DETAILS).first().click();
  125 |     const back = detailView(page).getByRole('button', { name: 'Back' })
  126 |       .or(detailView(page).getByRole('link', { name: 'Back' }));
  127 |     await expect(back).toBeVisible({ timeout: 15000 });
  128 |     await back.click();
  129 |     await expect(page.getByRole('table')).toBeVisible({ timeout: 20000 });
  130 |   });
  131 | 
  132 |   // ADO Test Case #65863: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65863
  133 |   test('TC-07: Edit device from details view', async ({ page }) => {
  134 |     test.setTimeout(60_000);
  135 |     await login(page);
  136 |     await gotoGrid(page);
  137 |     await page.locator(DETAILS).first().click();
  138 |     await toolBtn(page, /^Edit$/).click();
  139 |     await expect(toolBtn(page, /^Save$/)).toBeVisible({ timeout: 15000 });
  140 |     await expect(toolBtn(page, /^Cancel Form Edit$/)).toBeVisible();
  141 |   });
  142 | 
  143 |   // ADO Test Case #65864: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65864
  144 |   test('TC-08: Cancel edit in details view', async ({ page }) => {
  145 |     test.setTimeout(60_000);
  146 |     await login(page);
  147 |     await gotoGrid(page);
  148 |     await page.locator(DETAILS).first().click();
  149 |     await toolBtn(page, /^Edit$/).click();
  150 |     await expect(toolBtn(page, /^Cancel Form Edit$/)).toBeVisible({ timeout: 15000 });
  151 |     await toolBtn(page, /^Cancel Form Edit$/).click();
  152 |     await expect(toolBtn(page, /^Edit$/)).toBeVisible({ timeout: 15000 });
  153 |     await expect(toolBtn(page, /^Save$/)).toHaveCount(0);
  154 |   });
  155 | 
  156 |   // ADO Test Case #65865: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65865
  157 |   test('TC-09: Save edit in details view', async ({ page }) => {
  158 |     test.setTimeout(60_000);
  159 |     await login(page);
  160 |     await gotoGrid(page);
  161 |     await page.locator(DETAILS).first().click();
  162 |     await toolBtn(page, /^Edit$/).click();
  163 |     await expect(toolBtn(page, /^Save$/)).toBeVisible({ timeout: 15000 });
  164 |     // STEP: MODIFY the Model field
  165 |     const model = modelField(page);
  166 |     // Bounded toggle (not an unbounded append): appending each run eventually overflows the
  167 |     // field's server-side length limit → 500. Oscillate a ' x' suffix instead.
  168 |     const _cur = await model.inputValue();
  169 |     await model.fill(_cur.endsWith(' x') ? _cur.slice(0, -2) : _cur + ' x');
  170 |     // STEP: CLICK Save
  171 |     await toolBtn(page, /^Save$/).click();
  172 |     // ASSERT (BLOCKING) saved — returns to view mode (Edit visible again)
> 173 |     await expect(toolBtn(page, /^Edit$/)).toBeVisible({ timeout: 20000 });
      |                                           ^ Error: expect(locator).toBeVisible() failed
  174 |   });
  175 | 
  176 |   // ADO Test Case #65866: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65866
  177 |   test('TC-10: Edit device from index', async ({ page }) => {
  178 |     test.setTimeout(60_000);
  179 |     await login(page);
  180 |     await gotoGrid(page);
  181 |     // STEP: open the first device's edit view via the row edit icon (routes to mode=edit)
  182 |     await gotoFirstEditView(page);
  183 |     // ASSERT (BLOCKING) the edit view is shown (Save available)
  184 |     await expect(toolBtn(page, /^Save$/)).toBeVisible({ timeout: 15000 });
  185 |   });
  186 | 
  187 |   // ADO Test Case #65867: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65867
  188 |   test('TC-11: Save edit from index edit view', async ({ page }) => {
  189 |     test.setTimeout(60_000);
  190 |     await login(page);
  191 |     await gotoGrid(page);
  192 |     await gotoFirstEditView(page);
  193 |     await expect(toolBtn(page, /^Save$/)).toBeVisible({ timeout: 15000 });
  194 |     // STEP: MODIFY the Model field then Save
  195 |     const model = modelField(page);
  196 |     // Bounded toggle (not an unbounded append): appending each run eventually overflows the
  197 |     // field's server-side length limit → 500. Oscillate a ' x' suffix instead.
  198 |     const _cur = await model.inputValue();
  199 |     await model.fill(_cur.endsWith(' x') ? _cur.slice(0, -2) : _cur + ' x');
  200 |     await toolBtn(page, /^Save$/).click();
  201 |     // ASSERT (BLOCKING) saved — returns to view mode (Edit visible)
  202 |     await expect(toolBtn(page, /^Edit$/)).toBeVisible({ timeout: 20000 });
  203 |   });
  204 | 
  205 |   // ADO Test Case #65868: https://dev.azure.com/boxfusion/pd-dispatcher-V2/_workitems/edit/65868
  206 |   test('TC-12: Cancel edit from index edit view', async ({ page }) => {
  207 |     test.setTimeout(60_000);
  208 |     await login(page);
  209 |     await gotoGrid(page);
  210 |     await gotoFirstEditView(page);
  211 |     await expect(toolBtn(page, /^Cancel Form Edit$/)).toBeVisible({ timeout: 15000 });
  212 |     // STEP: CLICK Cancel Form Edit
  213 |     await toolBtn(page, /^Cancel Form Edit$/).click();
  214 |     // ASSERT the edit view closes without saving (Edit visible, Save gone)
  215 |     await expect(toolBtn(page, /^Edit$/)).toBeVisible({ timeout: 15000 });
  216 |     await expect(toolBtn(page, /^Save$/)).toHaveCount(0);
  217 |   });
  218 | });
  219 | 
```