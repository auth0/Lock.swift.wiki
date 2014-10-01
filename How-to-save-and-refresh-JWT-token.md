When an authentication is performed with the `offline_scope` included, it will return a `refresh_token` that can be used to request a new JWT token and avoid asking the user his/her credentials.

> We are using [UICKeyChainStore](https://github.com/kishikawakatsumi/UICKeyChainStore) to handle iOS Keychain access but you can use the library of your choice (or implement your own).

First thing we need to do is store both the `id_token` and `refresh_token` in the iOS Keychain after a successful authentication.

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

Then whenever you'll need to refresh the JWT token, for example when you get a `401 Unauthorized`.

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

