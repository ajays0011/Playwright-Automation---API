# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: account/user.positive.spec.ts >> User API - Positive Tests >> Get User Profile @smoke @regression >> should validate get user response schema @contract
- Location: tests/account/user.positive.spec.ts:118:9

# Error details

```
Error: Expected status 200, but received 401.
Response body: {
  "code": "1200",
  "message": "User not authorized!"
}
```

# Test source

```ts
  24  |       const password = generateStrongPassword();
  25  | 
  26  |       const response = await accountService.createUser({
  27  |         userName,
  28  |         password,
  29  |       });
  30  | 
  31  |       expect(response).toHaveValidStatus(HTTP_STATUS.CREATED);
  32  | 
  33  |       const body = response.body as Record<string, unknown>;
  34  |       expect(body.userID).toBeTruthy();
  35  |       expect(body.username).toBe(userName);
  36  |       expect(body.books).toEqual([]);
  37  |     });
  38  | 
  39  |     test('should validate create user response schema @contract', async ({
  40  |       accountService,
  41  |     }) => {
  42  |       const userName = generateUniqueUsername('create_schema');
  43  |       const password = generateStrongPassword();
  44  | 
  45  |       const response = await accountService.createUser({
  46  |         userName,
  47  |         password,
  48  |       });
  49  | 
  50  |       expect(response).toHaveValidStatus(HTTP_STATUS.CREATED);
  51  |       expect(response).toMatchSchema(createUserResponseSchema);
  52  |     });
  53  | 
  54  |     test('should return user with UUID format userID @regression', async ({
  55  |       accountService,
  56  |     }) => {
  57  |       const userName = generateUniqueUsername('create_uuid');
  58  |       const password = generateStrongPassword();
  59  | 
  60  |       const response = await accountService.createUser({
  61  |         userName,
  62  |         password,
  63  |       });
  64  | 
  65  |       const body = response.body as Record<string, unknown>;
  66  |       const uuidRegex =
  67  |         /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;
  68  |       expect(body.userID).toMatch(uuidRegex);
  69  |     });
  70  | 
  71  |     test('should create user within acceptable time @regression', async ({
  72  |       accountService,
  73  |     }) => {
  74  |       const userName = generateUniqueUsername('create_time');
  75  |       const password = generateStrongPassword();
  76  | 
  77  |       const response = await accountService.createUser({
  78  |         userName,
  79  |         password,
  80  |       });
  81  | 
  82  |       expect(response).toHaveValidStatus(HTTP_STATUS.CREATED);
  83  |       expect(response).toHaveResponseTime(envConfig.responseTimeThreshold);
  84  |     });
  85  | 
  86  |     test('should return correct content-type header @regression', async ({
  87  |       accountService,
  88  |     }) => {
  89  |       const userName = generateUniqueUsername('create_headers');
  90  |       const password = generateStrongPassword();
  91  | 
  92  |       const response = await accountService.createUser({
  93  |         userName,
  94  |         password,
  95  |       });
  96  | 
  97  |       expect.soft(response.headers['content-type']).toContain('application/json');
  98  |     });
  99  |   });
  100 | 
  101 |   /**
  102 |    * GET /Account/v1/User/{UUID} - Get User
  103 |    */
  104 |   test.describe('Get User Profile @smoke @regression', () => {
  105 |     test('should get user profile with valid userId @smoke', async ({
  106 |       testUser,
  107 |       authAccountService,
  108 |     }) => {
  109 |       const response = await authAccountService.getUser(testUser.userId);
  110 | 
  111 |       expect(response).toHaveValidStatus(HTTP_STATUS.OK);
  112 | 
  113 |       const body = response.body as Record<string, unknown>;
  114 |       expect(body.userId).toBe(testUser.userId);
  115 |       expect(body.username).toBe(testUser.userName);
  116 |     });
  117 | 
  118 |     test('should validate get user response schema @contract', async ({
  119 |       testUser,
  120 |       authAccountService,
  121 |     }) => {
  122 |       const response = await authAccountService.getUser(testUser.userId);
  123 | 
> 124 |       expect(response).toHaveValidStatus(HTTP_STATUS.OK);
      |                        ^ Error: Expected status 200, but received 401.
  125 |       expect(response).toMatchSchema(userResponseSchema);
  126 |     });
  127 | 
  128 |     test('should return user with books array @regression', async ({
  129 |       testUser,
  130 |       authAccountService,
  131 |     }) => {
  132 |       const response = await authAccountService.getUser(testUser.userId);
  133 | 
  134 |       const body = response.body as Record<string, unknown>;
  135 |       expect(Array.isArray(body.books)).toBe(true);
  136 |     });
  137 | 
  138 |     test('should respond within acceptable time @regression', async ({
  139 |       testUser,
  140 |       authAccountService,
  141 |     }) => {
  142 |       const response = await authAccountService.getUser(testUser.userId);
  143 | 
  144 |       expect(response).toHaveResponseTime(envConfig.responseTimeThreshold);
  145 |     });
  146 |   });
  147 | 
  148 |   /**
  149 |    * DELETE /Account/v1/User/{UUID} - Delete User
  150 |    */
  151 |   test.describe('Delete User @regression', () => {
  152 |     test('should delete user successfully @regression', async ({
  153 |       request,
  154 |       accountService,
  155 |     }) => {
  156 |       // Create a user specifically for deletion
  157 |       const userName = generateUniqueUsername('delete_pos');
  158 |       const password = generateStrongPassword();
  159 | 
  160 |       const createResponse = await accountService.createUser({
  161 |         userName,
  162 |         password,
  163 |       });
  164 |       expect(createResponse).toHaveValidStatus(HTTP_STATUS.CREATED);
  165 | 
  166 |       const userId = (createResponse.body as Record<string, string>).userID;
  167 | 
  168 |       // Generate token for the created user
  169 |       const { TokenManager } = await import('../../src/auth/token-manager');
  170 |       const tokenManager = new TokenManager(request);
  171 |       tokenManager.setCredentials(userName, password);
  172 |       const token = await tokenManager.getToken();
  173 | 
  174 |       // Delete the user
  175 |       const deleteResponse = await accountService.deleteUser(userId, {
  176 |         token,
  177 |       });
  178 | 
  179 |       expect(deleteResponse.status).toBeLessThanOrEqual(
  180 |         HTTP_STATUS.NO_CONTENT
  181 |       );
  182 |     });
  183 | 
  184 |     test('should not find user after deletion @regression', async ({
  185 |       request,
  186 |       accountService,
  187 |     }) => {
  188 |       // Create user
  189 |       const userName = generateUniqueUsername('delete_verify');
  190 |       const password = generateStrongPassword();
  191 | 
  192 |       const createResponse = await accountService.createUser({
  193 |         userName,
  194 |         password,
  195 |       });
  196 |       const userId = (createResponse.body as Record<string, string>).userID;
  197 | 
  198 |       // Authenticate
  199 |       const { TokenManager } = await import('../../src/auth/token-manager');
  200 |       const tokenManager = new TokenManager(request);
  201 |       tokenManager.setCredentials(userName, password);
  202 |       const token = await tokenManager.getToken();
  203 | 
  204 |       // Delete
  205 |       await accountService.deleteUser(userId, { token });
  206 | 
  207 |       // Verify user no longer exists (trying to get will fail)
  208 |       const getResponse = await accountService.getUser(userId, { token });
  209 |       expect(getResponse).toHaveValidStatus(HTTP_STATUS.UNAUTHORIZED);
  210 |     });
  211 |   });
  212 | 
  213 |   /**
  214 |    * Data consistency tests
  215 |    */
  216 |   test.describe('Data Consistency @regression', () => {
  217 |     test('should maintain data consistency between create and get @regression', async ({
  218 |       testUser,
  219 |       authAccountService,
  220 |     }) => {
  221 |       const response = await authAccountService.getUser(testUser.userId);
  222 | 
  223 |       expect(response).toHaveValidStatus(HTTP_STATUS.OK);
  224 | 
```