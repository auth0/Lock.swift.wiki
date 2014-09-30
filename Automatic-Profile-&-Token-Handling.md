This SDK can automatically save and handle the token for you. We'll learn how to do this through this Guide.

### 1. Create a Singleton for your Application Session

This SDK provides a class called `A0Session` which is the one that takes care of Storing and Getting new tokens when needed. You can read the [API Description](https://github.com/auth0/auth0.ios#a0session) to learn more about its methods and properties. 
We need to have only one `A0Session` for our entire App. For that, you can put it in a Singleton object. In this case, we'll create the `Application` singleton object and save it there:

````objc
//  Application.h

#import <foundation/Foundation.h>
#import <Auth0.iOS/Auth0.h>

@interface Application : NSObject {
    A0Session *session;
}

@property (nonatomic, retain) A0Session *session;

+ (Application*)sharedInstance;

@end
````
````objc
//  Application.m

#import "Application.h"
#import <Auth0.iOS/Auth0.h>

@implementation Application

@synthesize session;

#pragma mark Singleton Methods

+ (Application*)sharedInstance {
    static Application *sharedApplication = nil;
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        sharedApplication = [[self alloc] init];
    });
    return sharedApplication;
}

- (id)init {
    if (self = [super init]) {
        session = [A0Session newDefaultSession];
    }
    return self;
}

- (void)dealloc {
    // Should never be called, but just here for clarity really.
}

@end
````

### 2. Saving the Token and Profile in the signin

Now, we can use the `A0Session` to save the Token and Profile after a correct signin

````objc
- (IBAction)showSignIn:(id)sender {
    A0AuthenticationViewController *controller = [[A0AuthenticationViewController alloc] init];
    @weakify(self);
    controller.onAuthenticationBlock = ^(A0UserProfile *profile, A0Token *token) {
        @strongify(self);
        [[Application sharedInstance].session.dataSource storeToken:token andUserProfile:profile];
        [self dismissViewControllerAnimated:YES completion:nil];
        [self performSegueWithIdentifier:@"showProfile" sender:self];
    };
    [self presentViewController:controller animated:YES completion:nil];
}
````

### 3. Showing user information

From another controller, we can fetch the saved profile and display any of its properties.

````objc
- (void)viewWillAppear:(BOOL)animated {
    self.session = [Application sharedInstance].session;
    [self.profileImage sd_setImageWithURL: self.session.profile.picture];
    self.welcomeLabel.text = [NSString stringWithFormat:@"Welcome %@!", self.session.profile.name];
}
````

### 4. Using the Refresh Token to never show the Login window again

In most mobile apps, we don't want to show the Login window ever again. For that, we can use the `refresh_token` saved after the Signin to get a new JWT which is the token we use to call our API authenticated. For that, we'll used the [refreshIfExpiredWithSuccess](https://github.com/auth0/auth0.ios#a0sessionrefreshifexpiredwithsuccessfailure) method.

````objc

````

