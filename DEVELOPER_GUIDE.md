# 👋 Facebook Android SDK - Developer's Friendly Guide

**Welcome, Developer!** This guide is written in plain English to help you understand and integrate the Facebook Android SDK safely and effectively.

---

## 🎯 What This SDK Does (In Simple Terms)

Think of this SDK as a **secure bridge** between your Android app and Facebook's services. It handles:

- **Login**: Let users sign in with their Facebook account (no passwords stored in your app!)
- **Sharing**: Allow users to share content to Facebook
- **Analytics**: Understand how people use your app
- **App Links**: Deep linking to content in your app

---

## 🏗️ How It's Organized (The Building Blocks)

```
Your App
   ↓
┌─────────────────────────────────────────────────┐
│              facebook-android-sdk               │
│  ┌───────────────────────────────────────────┐  │
│  │      facebook-login / facebook-share      │  │  ← Features you use
│  │           facebook-messenger              │  │
│  └───────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────┐  │
│  │           facebook-common                 │  │  ← Shared utilities
│  └───────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────┐  │
│  │           facebook-core                   │  │  ← Foundation layer
│  └───────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
   ↓
Facebook Graph API (The Internet)
```

**Pro Tip:** Only include the modules you need! This keeps your app smaller and faster.

---

## 🚀 Getting Started (Step by Step)

### Step 1: Add to Your Project

Open your `app/build.gradle` file and add what you need:

```gradle
dependencies {
    // OPTION A: Just need login? Add this:
    implementation 'com.facebook.android:facebook-login:latest.release'
    
    // OPTION B: Need everything? Add this:
    implementation 'com.facebook.android:facebook-android-sdk:latest.release'
}
```

### Step 2: Configure Your App

Add these to your `AndroidManifest.xml` inside the `<application>` tag:

```xml
<!-- Tell the SDK about your Facebook App -->
<meta-data
    android:name="com.facebook.sdk.ApplicationId"
    android:value="@string/facebook_app_id"/>
    
<meta-data
    android:name="com.facebook.sdk.ClientToken"
    android:value="@string/facebook_client_token"/>

<!-- Required for login to work -->
<activity
    android:name="com.facebook.FacebookActivity"
    android:configChanges="keyboard|keyboardHidden|screenLayout|screenSize|orientation"
    android:theme="@android:style/Theme.Translucent.NoTitleBar"/>
```

### Step 3: Initialize the SDK

**Where:** In your Application class or main Activity

```kotlin
// In your Application class onCreate():
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        
        // Initialize Facebook SDK
        // The SDK will automatically use settings from AndroidManifest.xml
        FacebookSdk.sdkInitialize(applicationContext)
        
        // Enable logging for development (REMOVE IN PRODUCTION!)
        if (BuildConfig.DEBUG) {
            FacebookSdk.setIsDebugEnabled(true)
        }
    }
}
```

---

## 🔐 Security - What You Need to Know

### The Golden Rules

1. **Your users' passwords NEVER touch your app**
   - Facebook handles all password entry
   - You only receive tokens (like temporary access passes)

2. **Tokens expire for a reason**
   - Short-lived tokens: ~2 hours
   - Long-lived tokens: ~60 days
   - Always check expiration before using!

3. **Permissions are specific**
   - Only request what you need
   - Users see exactly what you're asking for
   - "public_profile" and "email" are most common

### Security Code Examples

**✅ Good: Check before using tokens**
```kotlin
fun makeSecureApiCall() {
    val token = AccessToken.getCurrentAccessToken()
    
    when {
        token == null -> {
            // No token - user needs to log in
            promptLogin()
        }
        token.isExpired -> {
            // Token expired - refresh or re-login
            refreshToken()
        }
        else -> {
            // Token is valid - proceed safely
            callGraphApi(token)
        }
    }
}
```

**❌ Bad: Never do this**
```kotlin
// DANGEROUS: Never log tokens!
Log.d("DEBUG", "Token: ${accessToken.token}")  // NEVER DO THIS!

// DANGEROUS: Never store tokens in plain text!
sharedPrefs.putString("token", accessToken.token)  // DON'T!

// DANGEROUS: Never ignore expiration!
callGraphApi(accessToken)  // WITHOUT CHECKING EXPIRATION!
```

---

## 📱 Common Tasks (Copy-Paste Ready)

### Task: Implement Facebook Login

```kotlin
class LoginActivity : AppCompatActivity() {
    
    private lateinit var callbackManager: CallbackManager
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_login)
        
        // Step 1: Create callback manager
        callbackManager = CallbackManager.Factory.create()
        
        // Step 2: Find the login button and set it up
        val loginButton: LoginButton = findViewById(R.id.login_button)
        loginButton.setPermissions(listOf("email", "public_profile"))
        
        // Step 3: Handle the result
        loginButton.registerCallback(callbackManager, object : FacebookCallback<LoginResult> {
            override fun onSuccess(result: LoginResult) {
                // 🎉 User logged in successfully!
                val token = result.accessToken
                Log.d("Login", "User ID: ${token.userId}")
                
                // Now you can make Graph API calls
                fetchUserProfile()
            }
            
            override fun onCancel() {
                // User pressed back or cancelled
                Toast.makeText(this@LoginActivity, 
                    "Login cancelled", Toast.LENGTH_SHORT).show()
            }
            
            override fun onError(error: FacebookException) {
                // Something went wrong
                Log.e("Login", "Error: ${error.message}")
                Toast.makeText(this@LoginActivity, 
                    "Login failed. Please try again.", Toast.LENGTH_SHORT).show()
            }
        })
    }
    
    // Don't forget this!
    override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
        super.onActivityResult(requestCode, resultCode, data)
        callbackManager.onActivityResult(requestCode, resultCode, data)
    }
    
    private fun fetchUserProfile() {
        val request = GraphRequest.newMeRequest(
            AccessToken.getCurrentAccessToken()
        ) { jsonObject, response ->
            // Handle user data
            val name = jsonObject?.getString("name")
            val email = jsonObject?.getString("email")
            Log.d("Profile", "Welcome, $name!")
        }
        
        val parameters = Bundle()
        parameters.putString("fields", "id,name,email")
        request.parameters = parameters
        request.executeAsync()
    }
}
```

### Task: Check Login Status

```kotlin
fun checkLoginStatus(): LoginStatus {
    val accessToken = AccessToken.getCurrentAccessToken()
    
    return when {
        accessToken == null -> LoginStatus.NOT_LOGGED_IN
        accessToken.isExpired -> LoginStatus.EXPIRED
        !accessToken.permissions.contains("email") -> LoginStatus.MISSING_PERMISSIONS
        else -> LoginStatus.LOGGED_IN
    }
}

enum class LoginStatus {
    LOGGED_IN,
    NOT_LOGGED_IN,
    EXPIRED,
    MISSING_PERMISSIONS
}
```

### Task: Logout User

```kotlin
fun logoutUser() {
    // This clears the token and logs the user out
    LoginManager.getInstance().logOut()
    
    // Now redirect to your login screen
    startActivity(Intent(this, LoginActivity::class.java))
    finish()
}
```

---

## 🐛 Troubleshooting (When Things Go Wrong)

### Problem: "SDK Not Initialized"

**What you see:**
```
FacebookSdkNotInitializedException: The SDK has not been initialized
```

**Why it happens:** You're trying to use the SDK before calling `sdkInitialize()`

**Fix:**
```kotlin
// In your Application class:
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        FacebookSdk.sdkInitialize(applicationContext)  // ADD THIS
    }
}

// Don't forget to register in AndroidManifest.xml:
<application
    android:name=".MyApp"  <!-- ADD THIS -->
    ...>
```

---

### Problem: "Invalid Key Hash"

**What you see:**
```
Invalid key hash. The key hash [ABC123...] does not match any stored key hashes.
```

**Why it happens:** Your app's signing key isn't registered with Facebook

**Fix:**
1. Get your key hash:
```kotlin
// Add this temporarily to see your key hash:
try {
    val info = packageManager.getPackageInfo(packageName, PackageManager.GET_SIGNATURES)
    for (signature in info.signatures) {
        val md = MessageDigest.getInstance("SHA")
        md.update(signature.toByteArray())
        Log.d("KeyHash", Base64.encodeToString(md.digest(), Base64.DEFAULT))
    }
} catch (e: Exception) {
    Log.e("KeyHash", "Error getting key hash", e)
}
```

2. Go to [Facebook Developers Console](https://developers.facebook.com)
3. Navigate to Settings > Basic > Key Hashes
4. Add your key hash

---

### Problem: Login Opens but Nothing Happens

**Possible causes:**
1. Activity result not forwarded
2. Callback manager not set up

**Fix:** Make sure you have this in your Activity:
```kotlin
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
    super.onActivityResult(requestCode, resultCode, data)
    callbackManager.onActivityResult(requestCode, resultCode, data)  // ESSENTIAL!
}
```

---

## 📋 Pre-Launch Checklist

Before submitting your app to the Play Store:

### Security Checks
- [ ] Remove all debug logging of tokens
- [ ] Set `FacebookSdk.setIsDebugEnabled(false)` for release
- [ ] Verify ProGuard/R8 rules are applied
- [ ] Confirm correct Facebook App ID (not development ID)
- [ ] Ensure Client Token is from production app

### Facebook Developer Console
- [ ] App is in "Live" mode (not Development)
- [ ] App Review completed for requested permissions
- [ ] Privacy Policy URL is set and valid
- [ ] Data deletion callback URL configured (if required)
- [ ] App icons and descriptions complete

### Code Quality
- [ ] Token expiration handled gracefully
- [ ] Error callbacks provide user-friendly messages
- [ ] Login/logout flows tested on multiple devices
- [ ] Tested with Facebook app installed AND uninstalled

---

## 🆘 Getting Help

### Where to Ask Questions

| Issue Type | Where to Go |
|------------|-------------|
| Bug in SDK | [GitHub Issues](https://github.com/facebook/facebook-android-sdk/issues) |
| Security Vulnerability | [Facebook Whitehat](https://www.facebook.com/whitehat) (DO NOT post publicly!) |
| Integration Help | [Stack Overflow](https://stackoverflow.com/questions/tagged/facebook-android-sdk) |
| Policy Questions | [Facebook Developer Support](https://developers.facebook.com/support/) |

### When Reporting Issues

**Include:**
- SDK version (from build.gradle)
- Android version tested
- Facebook app version (if installed)
- Steps to reproduce
- Error messages (sanitize any tokens!)

**Don't Include:**
- Access tokens
- Client secrets
- User data
- Screenshots with personal information

---

## 💡 Pro Tips from the Community

1. **Test Without Facebook App Installed**
   - The SDK falls back to web login
   - Users without Facebook app need this to work!

2. **Use Graph API Explorer First**
   - Test your API calls at [developers.facebook.com/tools/explorer](https://developers.facebook.com/tools/explorer)
   - Get the syntax right before coding

3. **Handle Permission Decline Gracefully**
   - Users can deny specific permissions
   - Check `declinedPermissions` on the token
   - Offer alternatives when possible

4. **Cache User Data Responsibly**
   - Don't call Graph API every screen load
   - Cache basic profile info locally
   - Respect user privacy settings

---

*Made with ❤️ for developers who want to integrate Facebook features safely and effectively.*

**Need more details?** Check out the official [Facebook Developer Documentation](https://developers.facebook.com/docs/android/).
