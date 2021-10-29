## 1. Identity Operations
Provides Identity operations like sign in, sign out.
To use it, you must first inherit as follows;
```csharp
 public class AccountService : IdentityOperations<UserManager, DbContext, Localizer, User, Role, Guid, LoginDTO >
```
### 1.1. Login
Login for incoming user. Returns a token if login informations are valid or the user is not lockedout. Otherwise returns the error list.
```csharp
 public virtual async Task<TLoginResultDTO> LoginAsync(ILoginDTO loginDTO,
                                                       bool isUserType,
                                                       IIdentityOperations<TUserManager, TDbContext, TLocalizer, TUser, TRole, TKey, TLoginResultDTO>.UserValidationByUserType userValidationByUserType,
                                                       DateTime tokenExpiredDate)
```
For example;
```csharp
await base.LoginAsync(loginDTO,
                      isMentor,
                      userValidationByUserType: ValidateUserAsync,
                      tokenExpiredDate: isMentor ? DateTime.Now.AddDays(100) : DateTime.Now.AddDays(5)).ConfigureAwait(false);
```

***

### 1.2. Logout
Logout from database. Returns null if already signed out.
```csharp
public virtual async Task<IdentityResult> LogoutAsync()
```
For example;
```csharp
await _accountService.LogoutAsync().ConfigureAwait(false);
```

***

### 1.3. Delete User 
Delete user by `userId`.
```csharp
public async Task DeleteUserAsync(Guid userId)
```
For example;
```csharp
await base.DeleteUserAsync(userId).ConfigureAwait(false);
```

***

### 1.4. Reset Password
Resetes current user's password.
```csharp
public async Task ResetPasswordAsync(string newPassword)
```
For example;
```csharp
await base.ResetPasswordAsync("123123").ConfigureAwait(false);
```

***

### 1.5. Change Current User Password
Change current user's password.
```csharp
public async Task<IdentityResult> ChangeCurrentUserPasswordAsync(string oldPassword, string newPassword)
```
For example;
```csharp
await base.ChangeCurrentUserPasswordAsync(passDTO.OldPassword, passDTO.NewPassword);
```

***

### 1.6. Change Password
Changes `user` password.
```csharp
public virtual async Task<IdentityResult> ChangePasswordAsync(TUser user, string currentPassword, string newPassword)
```
For example;
```csharp
await base.ChangePasswordAsync(user, passDTO.OldPassword, passDTO.NewPassword);
```

***
### 1.7. Change Email
Changes `user` email.
```csharp
public virtual async Task<IdentityResult> ChangeEmailAsync(TUser user, string newEmail, string token)
```
For example;
```csharp
await base.ChangeEmailAsync(user, "newEmail", "token");
```
***

### 1.7. Change Phone Number
Changes `user` phone number.
```csharp
public virtual async Task<IdentityResult> ChangePhoneNumberAsync(TUser user, string newPhoneNumber, string token)
```
For example;
```csharp
await base.ChangeEmailAsync(user, "newNumber", "token");
```
***

### 1.8. Validate User
Validating user to login.
```csharp
public virtual async Task<(TUser tUser, TLoginResultDTO loginResult)> ValidateUserAsync(ILoginDTO loginDTO, TUser user)
```
For example;
```csharp
await base.ValidateUserAsync(loginDTO, user).ConfigureAwait(false);
```

***
### 1.9. Generate Token with Role
Roll is added according to user type and token is produced.
```csharp
public virtual async Task<IToken> GenerateTokenWithRoleAsync(TUser user, DateTime tokenExpiredDate)
```
For example;
```csharp
await GenerateTokenWithRoleAsync(user: user, TokenExpiredDate).ConfigureAwait(false);
```

***
### 1.10. Generate Token
If Authentication is successful, JWT tokens are generated.
```csharp
public virtual IToken GenerateToken(string username, IList<string> roles, DateTime tokenExpiredDate)
```
For example;
```csharp
var newToken = GenerateToken(username: user.UserName, roles: roles, tokenExpiredDate);
```

***
### 1.11. Validate Token Get Expired Time
Decode process of token returns the time inside by decoding the token.
```csharp
public virtual DateTime? ValidateTokenGetExpiredTime(string token)
```
For example;
```csharp
var tokenExpiredDate = ValidateTokenGetExpiredTime("token");
```

***

### 1.12. Get Principal For Access Token
Returns claims in token for token decode.
```csharp
public virtual ClaimsPrincipal GetPrincipalForAccessToken(string token)
```
For example;
```csharp
var principalAccessToken = GetPrincipalForAccessToken("token");
```

***
***
