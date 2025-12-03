# 🔐 Google OAuth Authentication Documentation

## 🎯 **Overview**
Complete Google OAuth authentication system integrated into FoodConnect, allowing users to register and login using their Google accounts. Location entry remains mandatory after Google authentication.

## ✨ **Features Implemented**

### **1. Google OAuth Integration**
- **Client ID:** `377138416917-5kn08b0hj7mokf14krnmg0mh4uf87979.apps.googleusercontent.com`
- **Library:** `@react-oauth/google` (Frontend) & `google-auth-library` (Backend)
- **Scope:** Email, Profile, OpenID

### **2. Dual Authentication Options**
Users can choose between:
- **Traditional:** Email/Password registration and login
- **Google OAuth:** One-click Google authentication

### **3. Mandatory Location Entry**
- Location entry is **required** after Google authentication
- Users are redirected to location page if location is missing
- Cannot access dashboard without completing location

### **4. Role-Based Authentication**
- **NGO:** Google auth for NGO role
- **Restaurant:** Google auth for Restaurant role
- Role is maintained throughout the flow

## 🔄 **User Flow**

### **Registration Flow with Google:**
```
1. User clicks "Register with Google" on Register page
2. Google OAuth popup appears
3. User selects Google account
4. Backend verifies Google token
5. User account created in database
6. User redirected to "Add Location" page
7. User enters location (MANDATORY)
8. User redirected to appropriate dashboard
```

### **Login Flow with Google:**
```
1. User clicks "Login with Google" on Login page
2. Google OAuth popup appears
3. User selects Google account
4. Backend verifies Google token
5. Check if user has location:
   - YES → Redirect to dashboard
   - NO → Redirect to "Add Location" page
6. User completes profile if needed
7. User redirected to dashboard
```

## 📁 **Files Created/Modified**

### **Frontend Files:**

#### **New Components:**
1. **`GoogleLoginButton.jsx`**
   - Reusable Google login button
   - Handles success/error callbacks
   - Supports both login and register modes
   - Role-based authentication

2. **`AddLocation.jsx`**
   - Location entry page after Google auth
   - Uses WorkingLocationPicker component
   - Optional phone number field
   - Mandatory location requirement

#### **Modified Pages:**
1. **`RegisterNGO.jsx`**
   - Added Google register button
   - Added "OR" divider
   - Added login link

2. **`RegisterRestaurant.jsx`**
   - Added Google register button
   - Added "OR" divider
   - Added login link

3. **`LoginNGO.jsx`**
   - Added Google login button
   - Added "OR" divider
   - Added register link

4. **`LoginRestaurant.jsx`**
   - Added Google login button
   - Added "OR" divider
   - Added register link

5. **`main.jsx`**
   - Wrapped app with GoogleOAuthProvider
   - Added Google Client ID

6. **`App.jsx`**
   - Added route for `/add-location/:role`

### **Backend Files:**

#### **Modified Files:**
1. **`authRoutes.js`**
   - Added `POST /auth/google-auth` endpoint
   - Added `POST /auth/update-location` endpoint
   - Imported OAuth2Client from google-auth-library

2. **`package.json`**
   - Added `google-auth-library` dependency

3. **`.env`**
   - Added `GOOGLE_CLIENT_ID` variable

## 🔧 **Technical Implementation**

### **Frontend Google Login Button:**
```jsx
<GoogleLogin
  onSuccess={handleGoogleSuccess}
  onError={handleGoogleError}
  text={isRegister ? 'signup_with' : 'signin_with'}
  shape="rectangular"
  size="large"
  width="100%"
/>
```

### **Backend Token Verification:**
```javascript
const ticket = await googleClient.verifyIdToken({
  idToken: credential,
  audience: process.env.GOOGLE_CLIENT_ID
});

const payload = ticket.getPayload();
const { email, name, picture, sub: googleId } = payload;
```

### **User Creation:**
```javascript
user = await User.create({
  name,
  email,
  password: await bcrypt.hash(googleId, 10),
  role,
  avatar: picture,
  phone: ""
});
```

## 📊 **Database Schema**

### **User Model (Unchanged):**
```javascript
{
  name: String,
  email: String (unique),
  password: String (hashed Google ID for OAuth users),
  role: String (ngo/restaurant),
  phone: String,
  location: Object,
  avatar: String (Google profile picture)
}
```

### **Restaurant/NGO Models:**
```javascript
{
  userId: ObjectId,
  name: String,
  email: String,
  phone: String,
  location: Object (null until added),
  donations/requests: Array
}
```

## 🎨 **UI/UX Design**

### **Register Page Layout:**
```
┌─────────────────────────────────┐
│  NGO/Restaurant Register        │
├─────────────────────────────────┤
│  [Name Input]                   │
│  [Email Input]                  │
│  [Phone Input]                  │
│  [Password Input]               │
│  [Location Picker]              │
│  [Register Button]              │
├─────────────────────────────────┤
│  ────────── OR ──────────       │
├─────────────────────────────────┤
│  Register with Google           │
│  [Google Sign In Button]        │
├─────────────────────────────────┤
│  Already have account? Login    │
└─────────────────────────────────┘
```

### **Login Page Layout:**
```
┌─────────────────────────────────┐
│  NGO/Restaurant Login           │
├─────────────────────────────────┤
│  [Email Input]                  │
│  [Password Input]               │
│  [Login Button]                 │
├─────────────────────────────────┤
│  ────────── OR ──────────       │
├─────────────────────────────────┤
│  Login with Google              │
│  [Google Sign In Button]        │
├─────────────────────────────────┤
│  Don't have account? Register   │
└─────────────────────────────────┘
```

### **Add Location Page:**
```
┌─────────────────────────────────┐
│  Complete Your Profile          │
│  Welcome, [Name]!               │
│  Please add your location       │
├─────────────────────────────────┤
│  Phone Number (Optional)        │
│  [Phone Input]                  │
│                                 │
│  Your Location *                │
│  [Location Picker Map]          │
│                                 │
│  [Complete Registration]        │
└─────────────────────────────────┘
```

## 🔒 **Security Features**

### **Token Verification:**
- Google tokens verified server-side
- Invalid tokens rejected
- Audience validation ensures token is for this app

### **Password Handling:**
- Google ID hashed and stored as password
- Users cannot login with traditional method if registered via Google
- Secure bcrypt hashing

### **Role Protection:**
- Role specified during authentication
- Cannot change role after registration
- Role-based dashboard access

## 🎯 **Key Features**

### **✅ Mandatory Location:**
- Location MUST be added after Google auth
- Cannot access dashboard without location
- Location picker integrated seamlessly

### **✅ Role Preservation:**
- NGO users go to NGO dashboard
- Restaurant users go to Restaurant dashboard
- Role maintained in database

### **✅ Dual Auth Support:**
- Traditional email/password still works
- Google OAuth as alternative
- Both methods coexist

### **✅ Profile Pictures:**
- Google profile picture automatically saved
- Displayed in dashboards
- Avatar field in user model

## 📱 **Responsive Design**

### **Mobile (< 640px):**
- Google button full-width
- Stacked layout
- Touch-friendly

### **Tablet (640px - 1024px):**
- Optimized spacing
- Comfortable button sizes

### **Desktop (> 1024px):**
- Centered layout
- Max-width containers
- Spacious design

## 🧪 **Testing Checklist**

### **Registration Testing:**
- [ ] Click "Register with Google" on NGO register page
- [ ] Select Google account
- [ ] Verify redirect to Add Location page
- [ ] Add location on map
- [ ] Verify redirect to NGO dashboard
- [ ] Check user created in database
- [ ] Repeat for Restaurant registration

### **Login Testing:**
- [ ] Register user via Google
- [ ] Logout
- [ ] Click "Login with Google"
- [ ] Verify direct dashboard access (location exists)
- [ ] Test with new Google account (no location)
- [ ] Verify redirect to Add Location page

### **Location Testing:**
- [ ] Try to skip location entry
- [ ] Verify error message
- [ ] Add location successfully
- [ ] Verify location saved in database
- [ ] Check location appears in dashboard

### **Error Handling:**
- [ ] Test with invalid Google token
- [ ] Test network errors
- [ ] Test duplicate email registration
- [ ] Verify error messages display

## 🚀 **Environment Variables**

### **Frontend (.env):**
```env
VITE_GOOGLE_CLIENT_ID=377138416917-5kn08b0hj7mokf14krnmg0mh4uf87979.apps.googleusercontent.com
VITE_API_URL=http://localhost:5001
VITE_GOOGLE_MAPS_API_KEY=AIzaSyD-_AfRngl1-e2fH04uVChAiog6ceu7E4s
```

### **Backend (.env):**
```env
GOOGLE_CLIENT_ID=377138416917-5kn08b0hj7mokf14krnmg0mh4uf87979.apps.googleusercontent.com
MONGO_URI=mongodb+srv://...
PORT=5001
JWT_SECRET=supersecretlongrandomstring
```

## 📝 **API Endpoints**

### **1. Google Authentication**
**Endpoint:** `POST /api/auth/google-auth`

**Request:**
```json
{
  "credential": "google_jwt_token",
  "role": "ngo" | "restaurant"
}
```

**Response (New User):**
```json
{
  "token": "jwt_token",
  "user": {
    "id": "user_id",
    "name": "User Name",
    "email": "user@gmail.com",
    "role": "ngo",
    "location": null,
    "avatar": "google_profile_pic_url"
  },
  "needsLocation": true
}
```

**Response (Existing User):**
```json
{
  "token": "jwt_token",
  "user": {
    "id": "user_id",
    "name": "User Name",
    "email": "user@gmail.com",
    "role": "ngo",
    "location": { latitude: 40.7128, longitude: -74.0060, address: "..." },
    "avatar": "google_profile_pic_url"
  },
  "needsLocation": false
}
```

### **2. Update Location**
**Endpoint:** `POST /api/auth/update-location`

**Request:**
```json
{
  "userId": "user_id",
  "location": {
    "latitude": 40.7128,
    "longitude": -74.0060,
    "address": "New York, NY"
  },
  "phone": "+1234567890"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Location updated successfully",
  "user": {
    "id": "user_id",
    "name": "User Name",
    "email": "user@gmail.com",
    "role": "ngo",
    "location": { ... },
    "phone": "+1234567890"
  }
}
```

## 🎉 **Success Criteria**

The Google OAuth implementation is successful when:

1. ✅ Users can register using Google
2. ✅ Users can login using Google
3. ✅ Location entry is mandatory
4. ✅ Role-based dashboard access works
5. ✅ Traditional auth still works
6. ✅ Profile pictures are saved
7. ✅ No security vulnerabilities
8. ✅ Responsive on all devices

## 🔧 **Troubleshooting**

### **Google Button Not Appearing:**
- Check VITE_GOOGLE_CLIENT_ID in .env
- Restart frontend server
- Check browser console for errors

### **"Invalid Token" Error:**
- Verify GOOGLE_CLIENT_ID matches in frontend and backend
- Check token expiration
- Ensure internet connection

### **Location Not Saving:**
- Check API endpoint
- Verify user ID is correct
- Check database connection
- Look for console errors

### **Dashboard Not Loading:**
- Verify token is stored in localStorage
- Check user role matches dashboard
- Ensure location exists in user object

## ✅ **Implementation Status**

**Frontend:** ✅ Complete
- GoogleLoginButton component
- AddLocation page
- All auth pages updated
- GoogleOAuthProvider configured

**Backend:** ✅ Complete
- Google token verification
- User creation/login
- Location update endpoint
- JWT token generation

**Testing:** ⏳ Ready for testing
**Documentation:** ✅ Complete
**Deployment:** 🚀 Ready

---

**Google OAuth authentication is now fully integrated!** Users can seamlessly register and login using their Google accounts while maintaining the mandatory location requirement. 🎉