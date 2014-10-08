When an authentication is performed with the `offline_scope` included, it will return a [refresh token](https://docs.auth0.com/refresh-token) that can be used to request a new JWT token and avoid asking the user his/her 
credentials again.

> We are using [UICKeyChainStore](https://github.com/kishikawakatsumi/UICKeyChainStore) to handle iOS Keychain access but you can use the library of your choice (or implement your own).

First thing we need to do is store the `id_token`, `refresh_token` and `profile` in the iOS Keychain after a successful authentication.

```objc
A0AuthenticationViewController *controller = [[A0AuthenticationViewController alloc] init];
@weakify(self);
controller.onAuthenticationBlock = ^(A0UserProfile *profile, A0Token *token) {
   @strongify(self);
   UICKeyChainStore *store = [UICKeyChainStore keyChainStoreWithService:@"Auth0"];
   [store setString:token.idToken forKey:@"id_token"];
   [store setString:token.refreshToken forKey:@"refresh_token"];
   [store setData:[NSKeyedArchiver archivedDataWithRootObject:profile] forKey:@"profile"];
   [store synchronize];
   
   [self dismissViewControllerAnimated:YES completion:nil];
};
[self presentViewController:controller animated:YES completion:nil];
```

Once you have that stored, you can at any point request a new `id_token` using the `refresh_token` with Auth0 API. A good moment to do this would be when you get a 401 when calling your server. This is the code snippet you need to do:

```objc
NSString* refreshToken = [self.store stringForKey: @"refresh_token"];
[[A0APIClient sharedClient] delegationWithRefreshToken:refreshToken parameters:nil success:^(A0Token *token) {
    @strongify(self);
    [self.store setString:token.idToken forKey:@"id_token"];
    [self.store synchronize];
    //Everything its OK!
} failure:^(NSError *error) {
    @strongify(self);
    [self.store removeAllItems];
    [self.store synchronize];
    //Show Login
}];
```

If you need to show profile information in your application, just retrieve the saved profile and pick what you need. For example:

```objc
A0UserProfile *profile = [NSKeyedUnarchiver unarchiveObjectWithData:[self.store dataForKey:@"profile"]];
self.nameLabel.text = profile.name;
self.emailLabel.text = profile.email;
```