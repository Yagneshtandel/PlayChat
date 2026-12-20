# PlayChat
PlayChat - Social Chat and Gaming App
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PlayChat 💜</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

body {
  min-height: 100vh;
  background: linear-gradient(135deg, #10051d, #32104c, #160923);
  color: white;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.container {
  width: 100%;
  max-width: 420px;
  background: rgba(30, 13, 45, 0.96);
  border: 1px solid #75449a;
  border-radius: 22px;
  padding: 28px 22px;
  box-shadow: 0 10px 40px #0008;
  text-align: center;
}

.logo {
  font-size: 35px;
  font-weight: bold;
  color: #d9a8ff;
  margin-bottom: 8px;
}

.description {
  color: #c9b4d8;
  margin-bottom: 25px;
}

h2 {
  margin-bottom: 20px;
}

input {
  width: 100%;
  padding: 14px;
  margin: 9px 0;
  border: 1px solid #70458b;
  border-radius: 10px;
  background: #1b0d29;
  color: white;
  outline: none;
  font-size: 15px;
}

input:focus {
  border-color: #c78cff;
}

.main-btn {
  width: 100%;
  padding: 14px;
  margin-top: 15px;
  background: linear-gradient(90deg, #8d43c7, #c06bff);
  border: none;
  border-radius: 10px;
  color: white;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
}

.link {
  color: #d9a8ff;
  cursor: pointer;
  margin-top: 18px;
  display: inline-block;
  font-size: 14px;
}

.hidden {
  display: none !important;
}

.message {
  margin-top: 15px;
  color: #d9a8ff;
  font-size: 14px;
  overflow-wrap: anywhere;
}

.home-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 13px;
  margin-top: 25px;
}

.home-grid button {
  background: #29163d;
  color: white;
  border: 1px solid #74449a;
  border-radius: 16px;
  padding: 25px 8px;
  font-size: 17px;
  cursor: pointer;
}

.home-grid button:active {
  background: #593078;
}

.profile {
  background: #29163d;
  padding: 15px;
  border-radius: 12px;
  margin: 15px 0;
  overflow-wrap: anywhere;
}

.logout {
  background: #6d294e;
  margin-top: 20px;
}
</style>
</head>

<body>

<div class="container">

  <div class="logo">💜 PlayChat</div>
  <p class="description">Your world. Your friends.</p>

  <!-- LOGIN PAGE -->
  <div id="loginPage">
    <h2>Welcome Back!</h2>

    <input id="loginEmail" type="email"
      placeholder="Email address">

    <input id="loginPassword" type="password"
      placeholder="Password">

    <button class="main-btn" id="loginBtn">
      Login
    </button>

    <span class="link" id="forgotBtn">
      Forgot Password?
    </span>

    <br>

    <span class="link" id="showSignup">
      Don't have an account? Sign Up
    </span>

    <p class="message" id="loginMessage"></p>
  </div>

  <!-- SIGNUP PAGE -->
  <div id="signupPage" class="hidden">
    <h2>Create Account</h2>

    <input id="signupName" type="text"
      placeholder="Your name">

    <input id="signupEmail" type="email"
      placeholder="Email address">

    <input id="signupPassword" type="password"
      placeholder="Create password">

    <button class="main-btn" id="signupBtn">
      Create Account
    </button>

    <span class="link" id="showLogin">
      Already have an account? Login
    </span>

    <p class="message" id="signupMessage"></p>
  </div>

  <!-- HOME PAGE -->
  <div id="homePage" class="hidden">
    <h2>Welcome to PlayChat 💜</h2>
    <p class="description">Let's explore your world!</p>

    <div class="profile">
      <h3 id="userName">Player</h3>
      <p id="userEmail"></p>
    </div>

    <div class="home-grid">
      <button onclick="openFeature('Chats')">
        💬<br>Chats
      </button>

      <button onclick="openFeature('Stories')">
        📸<br>Stories
      </button>

      <button onclick="openFeature('Videos')">
        🎥<br>Videos
      </button>

      <button onclick="openFeature('Games')">
        🎮<br>Games
      </button>

      <button onclick="openFeature('Explore')">
        🌍<br>Explore
      </button>

      <button onclick="openFeature('Profile')">
        👤<br>Profile
      </button>
    </div>

    <p class="message" id="homeMessage">
      Select a feature to get started!
    </p>

    <button class="main-btn logout" id="logoutBtn">
      Logout
    </button>
  </div>

</div>

<script type="module">
import { initializeApp } from
"https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";

import {
  getAuth,
  createUserWithEmailAndPassword,
  signInWithEmailAndPassword,
  sendPasswordResetEmail,
  updateProfile,
  onAuthStateChanged,
  signOut
} from
"https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";

// YOUR FIREBASE CONFIG
const firebaseConfig = {
  apiKey: "AIzaSyCZjnqcUwxFYULFfDARRzR_xW12vTkr1YA",
  authDomain: "playchat-2bbb7.firebaseapp.com",
  projectId: "playchat-2bbb7",
  storageBucket: "playchat-2bbb7.firebasestorage.app",
  messagingSenderId: "853486936203",
  appId: "1:853486936203:web:e237134f66cdc42388748e",
  measurementId: "G-0S2TMVFYSS"
};

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);

const $ = id => document.getElementById(id);

function showPage(page) {
  ["loginPage", "signupPage", "homePage"].forEach(id => {
    $(id).classList.add("hidden");
  });
  $(page).classList.remove("hidden");
}

function showHome(user) {
  showPage("homePage");
  $("userName").textContent =
    user.displayName || "PlayChat User";
  $("userEmail").textContent = user.email || "";
}

// Show signup
$("showSignup").onclick = () => {
  $("signupMessage").textContent = "";
  showPage("signupPage");
};

// Show login
$("showLogin").onclick = () => {
  $("loginMessage").textContent = "";
  showPage("loginPage");
};

// CREATE ACCOUNT
$("signupBtn").onclick = async () => {
  const name = $("signupName").value.trim();
  const email = $("signupEmail").value.trim();
  const password = $("signupPassword").value;

  if (!name || !email || !password) {
    $("signupMessage").textContent =
      "Please fill all fields.";
    return;
  }

  if (password.length < 6) {
    $("signupMessage").textContent =
      "Password must be at least 6 characters.";
    return;
  }

  $("signupBtn").disabled = true;
  $("signupMessage").textContent = "Creating account...";

  try {
    const result = await createUserWithEmailAndPassword(
      auth, email, password
    );

    await updateProfile(result.user, {
      displayName: name
    });

    showHome(result.user);
  } catch (error) {
    $("signupMessage").textContent = error.message;
  } finally {
    $("signupBtn").disabled = false;
  }
};

// LOGIN
$("loginBtn").onclick = async () => {
  const email = $("loginEmail").value.trim();
  const password = $("loginPassword").value;

  if (!email || !password) {
    $("loginMessage").textContent =
      "Enter email and password.";
    return;
  }

  $("loginBtn").disabled = true;
  $("loginMessage").textContent = "Logging in...";

  try {
    const result = await signInWithEmailAndPassword(
      auth, email, password
    );

    showHome(result.user);
  } catch (error) {
    $("loginMessage").textContent = error.message;
  } finally {
    $("loginBtn").disabled = false;
  }
};

// FORGOT PASSWORD
$("forgotBtn").onclick = async () => {
  const email = $("loginEmail").value.trim();

  if (!email) {
    $("loginMessage").textContent =
      "Enter your email first.";
    return;
  }

  try {
    await sendPasswordResetEmail(auth, email);
    $("loginMessage").textContent =
      "Password reset email sent!";
  } catch (error) {
    $("loginMessage").textContent = error.message;
  }
};

// HOME FEATURES
window.openFeature = feature => {
  $("homeMessage").textContent =
    feature + " feature is coming soon! 💜";
};

// LOGOUT
$("logoutBtn").onclick = async () => {
  try {
    await signOut(auth);
    showPage("loginPage");
    $("loginPassword").value = "";
    $("loginMessage").textContent = "Logged out successfully.";
  } catch (error) {
    $("homeMessage").textContent = error.message;
  }
};

// Keep user logged in after refresh
onAuthStateChanged(auth, user => {
  if (user) {
    showHome(user);
  } else {
    showPage("loginPage");
  }
});
</script>

</body>
</html>
