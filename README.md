# Class10th-Materials-
Hello Students this web page is for u all... just register your name and get materials
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="utf-8" />
	<meta name="viewport" content="width=device-width, initial-scale=1" />
	<title>Class 10th Study Materials</title>
	<style>
		:root { --accent:#2b6cb0; --bg:#f7fafc; --card:#ffffff; --muted:#6b7280 }
		html,body{height:100%;margin:0;font-family:Inter,system-ui,Segoe UI,Roboto,Arial}
		body{display:flex;align-items:center;justify-content:center;background:linear-gradient(180deg,#eef2ff,white)}
		.card{width:100%;max-width:520px;background:var(--card);padding:28px;border-radius:12px;box-shadow:0 6px 24px rgba(11,15,26,0.08)}
		h1{margin:0 0 8px;font-size:20px}
		p.lead{margin:0 0 18px;color:var(--muted)}
		label{display:block;font-size:13px;margin-top:12px;color:#111827}
		input[type=email],input[type=tel]{width:100%;padding:10px 12px;margin-top:6px;border:1px solid #e6e9ef;border-radius:8px;font-size:15px}
		.row{display:flex;gap:12px}
		button{margin-top:18px;background:var(--accent);color:white;padding:10px 14px;border:none;border-radius:10px;font-weight:600;cursor:pointer}
		.msg{margin-top:12px;font-size:14px}
		.error{color:#dc2626}
		.success{color:#059669}
		.note{margin-top:8px;font-size:13px;color:var(--muted)}
		@media (max-width:420px){.card{margin:16px}}
	</style>
</head>
<body>
	<div class="card">
		<h1>Get Class 10th Study Materials</h1>
		<p class="lead">Enter your email and mobile. We'll send the materials soon.</p>

		<form id="form">
			<label for="email">Email</label>
			<input id="email" name="email" type="email" placeholder="you@example.com" required />

			<label for="mobile">Mobile Number</label>
			<input id="mobile" name="mobile" type="tel" inputmode="numeric" placeholder="10-digit mobile" minlength="10" maxlength="15" required />

			<button id="submit">Submit</button>
		</form>

		<p class="note">If Firebase config is not provided, submissions are saved locally in your browser until you configure Firebase.</p>
		<p id="msg" class="msg" aria-live="polite"></p>
	</div>

	<script type="module">
		import { initializeApp } from "https://www.gstatic.com/firebasejs/9.6.1/firebase-app.js";
		import { getFirestore, collection, addDoc } from "https://www.gstatic.com/firebasejs/9.6.1/firebase-firestore.js";

		const firebaseConfig = {
			apiKey: "YOUR_API_KEY",
			authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
			projectId: "YOUR_PROJECT_ID",
			storageBucket: "YOUR_PROJECT_ID.appspot.com",
			messagingSenderId: "YOUR_SENDER_ID",
			appId: "YOUR_APP_ID"
		};

		const isFirebaseConfigured = !Object.values(firebaseConfig).some(v => typeof v === 'string' && v.includes('YOUR_'));

		let db = null;
		if (isFirebaseConfigured) {
			try {
				const app = initializeApp(firebaseConfig);
				db = getFirestore(app);
			} catch (err) {
				console.warn('Firebase init failed:', err);
			}
		} else {
			console.info('Firebase not configured — using local fallback. Replace placeholders in the firebaseConfig to enable Firestore.');
		}

		const form = document.getElementById('form');
		const emailInput = document.getElementById('email');
		const mobileInput = document.getElementById('mobile');
		const submitBtn = document.getElementById('submit');
		const msgEl = document.getElementById('msg');

		function showMessage(text, type=''){
			msgEl.textContent = text;
			msgEl.className = 'msg ' + (type === 'error' ? 'error' : type === 'success' ? 'success' : '');
		}

		form.addEventListener('submit', async (e) => {
			e.preventDefault();
			const email = emailInput.value.trim();
			const mobile = mobileInput.value.replace(/\D/g,'');

			if (!/^\S+@\S+\.\S+$/.test(email)) { showMessage('Please enter a valid email.', 'error'); return; }
			if (!/^\d{10}$/.test(mobile)) { showMessage('Please enter a 10-digit mobile number.', 'error'); return; }

			submitBtn.disabled = true;
			showMessage('Submitting...');

			const payload = { email, mobile, createdAt: new Date().toISOString() };

			try {
				if (db) {
					await addDoc(collection(db, 'users'), payload);
					showMessage('Materials will be sent soon!', 'success');
				} else {
					const key = 'local_users';
					const arr = JSON.parse(localStorage.getItem(key) || '[]');
					arr.push(payload);
					localStorage.setItem(key, JSON.stringify(arr));
					showMessage('Saved locally. Configure Firebase to submit online.', 'success');
				}
				form.reset();
			} catch (err) {
				console.error(err);
				showMessage('Submission failed — check console for details.', 'error');
			} finally {
				submitBtn.disabled = false;
			}
		});
	</script>
</body>
</html>