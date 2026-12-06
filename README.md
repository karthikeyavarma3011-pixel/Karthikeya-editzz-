<!DOCTYPE html>  <html lang="en">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>Karthikeya Editzz | Pro Video & Photo Editing</title>  
  <style>  
    :root {  
      --bg: #0b0d14;  
      --surface: #141824;  
      --surface-2: #1c2233;  
      --primary: #7c3aed;  
      --primary-hover: #6d28d9;  
      --accent: #06b6d4;  
      --success: #10b981;  
      --warning: #f59e0b;  
      --danger: #ef4444;  
      --text: #f3f4f6;  
      --muted: #9ca3af;  
      --border: #2a3146;  
    }  
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', system-ui, sans-serif; }  
    body { background: var(--bg); color: var(--text); line-height: 1.5; }  /* Festival Banner */  
#festival-banner {  
  background: linear-gradient(90deg, #f59e0b, #ec4899, #7c3aed);  
  color: #fff; text-align: center; padding: 10px 16px;  
  font-weight: 700; font-size: 0.95rem; display: none;  
}  

/* Navbar */  
nav {  
  display: flex; justify-content: space-between; align-items: center;  
  padding: 16px 5%; background: rgba(20, 24, 36, 0.95);  
  border-bottom: 1px solid var(--border); position: sticky; top: 0; z-index: 50;  
}  
.logo { font-size: 1.5rem; font-weight: 800; letter-spacing: 0.5px; }  
.logo span { color: var(--accent); }  
.nav-actions { display: flex; gap: 12px; align-items: center; }  

button {  
  cursor: pointer; border: none; border-radius: 8px; font-weight: 600;  
  transition: 0.2s; padding: 10px 16px; font-size: 0.9rem;  
}  
.btn-primary { background: var(--primary); color: #fff; }  
.btn-primary:hover { background: var(--primary-hover); }  
.btn-outline { background: transparent; color: var(--text); border: 1px solid var(--border); }  
.btn-outline:hover { border-color: var(--accent); color: var(--accent); }  
.btn-success { background: var(--success); color: #fff; }  
.btn-danger { background: rgba(239, 68, 68, 0.15); color: var(--danger); border: 1px solid rgba(239, 68, 68, 0.3); }  
.btn-danger:hover { background: var(--danger); color: #fff; }  
.btn-sm { padding: 6px 12px; font-size: 0.8rem; }  

.notif-btn { position: relative; background: var(--surface-2); color: var(--text); }  
.badge {  
  position: absolute; top: -6px; right: -6px; background: var(--danger);  
  color: #fff; font-size: 0.7rem; padding: 2px 6px; border-radius: 99px; display: none;  
}  

/* Hero */  
.hero {  
  text-align: center; padding: 64px 5% 40px;  
  background: radial-gradient(circle at top, rgba(124, 58, 237, 0.18), transparent 60%);  
}  
.hero h1 { font-size: 2.6rem; margin-bottom: 12px; }  
.hero p { color: var(--muted); max-width: 600px; margin: 0 auto 24px; }  

/* Container & Grid */  
.container { max-width: 1150px; margin: 0 auto; padding: 24px 5% 60px; }  
.section-title { font-size: 1.6rem; margin-bottom: 20px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; }  

.grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(290px, 1fr)); gap: 20px; }  
.card {  
  background: var(--surface); border: 1px solid var(--border); border-radius: 14px;  
  padding: 20px; display: flex; flex-direction: column; justify-content: space-between;  
}  
.card:hover { border-color: var(--primary); }  
.cat-tag {  
  display: inline-block; font-size: 0.75rem; padding: 4px 10px; border-radius: 99px;  
  background: rgba(6, 182, 212, 0.15); color: var(--accent); margin-bottom: 10px; width: fit-content;  
}  
.card h3 { font-size: 1.2rem; margin-bottom: 8px; }  
.card p { color: var(--muted); font-size: 0.9rem; margin-bottom: 16px; }  
.price-row { display: flex; align-items: baseline; gap: 10px; margin-bottom: 14px; }  
.price { font-size: 1.5rem; font-weight: 800; color: #fff; }  
.old-price { text-decoration: line-through; color: var(--muted); font-size: 1rem; }  

/* Referral Section */  
.referral-box {  
  background: linear-gradient(135deg, var(--surface), #1e1b4b);  
  border: 1px solid var(--primary); border-radius: 16px; padding: 28px; margin-top: 50px;  
}  
.ref-flex { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 16px; }  
input, select, textarea {  
  background: var(--surface-2); border: 1px solid var(--border); color: var(--text);  
  padding: 10px 14px; border-radius: 8px; width: 100%; font-size: 0.9rem;  
}  
input:focus, select:focus { outline: none; border-color: var(--accent); }  

/* Admin Panel */  
#admin-view { display: none; }  
.admin-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; margin-bottom: 24px; }  
@media (max-width: 768px) { .admin-grid { grid-template-columns: 1fr; } }  
.panel { background: var(--surface); border: 1px solid var(--border); border-radius: 14px; padding: 20px; margin-bottom: 24px; }  
.admin-grid .panel { margin-bottom: 0; }  
.form-group { margin-bottom: 12px; }  
.form-group label { display: block; font-size: 0.85rem; color: var(--muted); margin-bottom: 4px; }  
.divider { border: 0; border-top: 1px solid var(--border); margin: 18px 0; }  

table { width: 100%; border-collapse: collapse; margin-top: 12px; font-size: 0.88rem; }  
th, td { text-align: left; padding: 12px; border-bottom: 1px solid var(--border); }  
th { color: var(--muted); font-weight: 600; }  

/* Modal */  
.modal-backdrop {  
  position: fixed; inset: 0; background: rgba(0,0,0,0.75);  
  display: none; justify-content: center; align-items: center; z-index: 100; padding: 16px;  
}  
.modal {  
  background: var(--surface); border: 1px solid var(--border); border-radius: 16px;  
  max-width: 460px; width: 100%; padding: 24px;  
}  
.modal-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px; }  

/* Toast Notification */  
#toast {  
  position: fixed; bottom: 24px; right: 24px; background: var(--success); color: #fff;  
  padding: 14px 20px; border-radius: 10px; font-weight: 600; display: none;  
  box-shadow: 0 10px 25px rgba(0,0,0,0.4); z-index: 200;  
}

  </style>  
</head>  
<body>    <!-- Dynamic Festival Offer Banner -->    <div id="festival-banner"></div>    <!-- Navbar -->    <nav>  
    <div class="logo">Karthikeya <span>Editzz</span></div>  
    <div class="nav-actions">  
      <button class="btn-outline" id="toggle-view-btn" onclick="toggleAdminView()">Owner Desk</button>  
      <button class="notif-btn" onclick="openAdminOrders()" title="New Order Notifications">  
        🔔 <span class="badge" id="notif-badge">0</span>  
      </button>  
    </div>  
  </nav>    <!-- CUSTOMER STOREFRONT VIEW -->    <div id="storefront-view">  
    <section class="hero">  
      <h1>Cinematic Edits That Grow Your Brand</h1>  
      <p>Professional Reels, YouTube Videos, Thumbnails & Motion Graphics at transparent market prices. Fast turnaround guaranteed.</p>  
    </section>  <div class="container">  
  <div class="section-title">  
    <span>Our Editing Menu</span>  
  </div>  
  <div class="grid" id="services-grid"></div>  

  <!-- Customer Referral Hub -->  
  <div class="referral-box">  
    <h2 id="store-ref-heading">🎁 Refer a Friend & Earn 15% Off!</h2>  
    <p style="color: var(--muted); margin-top: 6px;" id="store-ref-subtext">  
      Share your unique referral code with friends. Once they complete their <strong>first order</strong>, you automatically unlock a <strong>15% discount</strong> on your next edit!  
    </p>  
    <div class="ref-flex">  
      <input type="text" id="ref-phone-input" placeholder="Enter your WhatsApp / Phone number to get or check your code" style="max-width: 380px;" />  
      <button class="btn-primary" onclick="checkOrCreateReferral()">Get My Code / Check Rewards</button>  
    </div>  
    <div id="ref-result" style="margin-top: 14px; font-size: 0.95rem;"></div>  
  </div>  
</div>

  </div>    <!-- OWNER DESK VIEW -->    <div id="admin-view" class="container">  
    <div class="section-title">  
      <span>Owner Desk — Karthikeya Editzz</span>  
      <button class="btn-outline btn-sm" onclick="toggleAdminView()">← Back to Storefront</button>  
    </div>  <div class="admin-grid">  
  <!-- Offer Controls: Festival + Referral Reward % -->  
  <div class="panel">  
    <h3 style="margin-bottom: 12px;">🎉 Offer Controls</h3>  
    <div class="form-group">  
      <label>Festival / Offer Name</label>  
      <input type="text" id="fest-name" placeholder="e.g., Sankranti Mega Sale" />  
    </div>  
    <div class="form-group">  
      <label>Festival Discount (%)</label>  
      <input type="number" id="fest-discount" min="0" max="80" placeholder="e.g., 20" />  
    </div>  
    <div style="display: flex; gap: 10px; margin-top: 10px;">  
      <button class="btn-success" onclick="saveFestivalOffer(true)">Activate Offer</button>  
      <button class="btn-outline" onclick="saveFestivalOffer(false)">Turn Off</button>  
    </div>  

    <hr class="divider" />  

    <h4 style="margin-bottom: 10px; color: var(--accent);">🎁 Referral Reward Setting</h4>  
    <div style="display: flex; gap: 10px; align-items: flex-end;">  
      <div class="form-group" style="flex:1; margin-bottom:0;">  
        <label>Reward Discount per Referral (%)</label>  
        <input type="number" id="ref-reward-pct" min="1" max="75" placeholder="e.g., 15" />  
      </div>  
      <button class="btn-primary" onclick="saveReferralRewardPct()">Update Reward %</button>  
    </div>  
  </div>  

  <!-- Add New Product -->  
  <div class="panel">  
    <h3 style="margin-bottom: 12px;">➕ Add New Editing Service</h3>  
    <div class="form-group">  
      <label>Service Title</label>  
      <input type="text" id="prod-name" placeholder="e.g., Wedding Teaser Edit" />  
    </div>  
    <div style="display: flex; gap: 10px;">  
      <div class="form-group" style="flex:1;">  
        <label>Category</label>  
        <input type="text" id="prod-cat" placeholder="e.g., Video / Photo" />  
      </div>  
      <div class="form-group" style="flex:1;">  
        <label>Price (₹)</label>  
        <input type="number" id="prod-price" placeholder="e.g., 1999" />  
      </div>  
    </div>  
    <div class="form-group">  
      <label>Delivery Time & Short Description</label>  
      <input type="text" id="prod-desc" placeholder="e.g., 48 hrs delivery • Color grading + music sync" />  
    </div>  
    <button class="btn-primary" onclick="addNewProduct()">Add to Menu</button>  
  </div>  
</div>  

<!-- Issue & Manage Referral Codes -->  
<div class="panel">  
  <h3 style="margin-bottom: 14px;">🎟️ Issue New Referral Codes</h3>  
  <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 12px; align-items: end;">  
    <div class="form-group" style="margin-bottom:0;">  
      <label>Customer / Partner Name</label>  
      <input type="text" id="new-ref-name" placeholder="e.g., Sai Kiran" />  
    </div>  
    <div class="form-group" style="margin-bottom:0;">  
      <label>Phone / WhatsApp Number</label>  
      <input type="text" id="new-ref-phone" placeholder="10-digit number" />  
    </div>  
    <div class="form-group" style="margin-bottom:0;">  
      <label>Custom Code (Optional)</label>  
      <input type="text" id="new-ref-code" placeholder="e.g., SAI20 (blank = auto)" />  
    </div>  
    <div class="form-group" style="margin-bottom:0;">  
      <label>Bonus Rewards to Gift</label>  
      <input type="number" id="new-ref-bonus" value="0" min="0" />  
    </div>  
    <button class="btn-primary" onclick="createCustomReferral()">Create Code</button>  
  </div>  

  <div style="overflow-x: auto; margin-top: 16px;">  
    <table>  
      <thead>  
        <tr>  
          <th>Code</th>  
          <th>Owner Name</th>  
          <th>Phone</th>  
          <th>Times Used</th>  
          <th>Available Rewards</th>  
          <th>Action</th>  
        </tr>  
      </thead>  
      <tbody id="referrals-tbody"></tbody>  
    </table>  
  </div>  
</div>  

<!-- Orders Section -->  
<div class="panel">  
  <div style="display: flex; justify-content: space-between; align-items: center;">  
    <h3>📦 Incoming Orders</h3>  
    <button class="btn-outline btn-sm" onclick="clearNotifications()">Mark Notifications Read</button>  
  </div>  
  <div style="overflow-x: auto;">  
    <table>  
      <thead>  
        <tr>  
          <th>Order ID</th>  
          <th>Customer</th>  
          <th>Service</th>  
          <th>Footage Link</th>  
          <th>Total Paid</th>  
          <th>Referral Used</th>  
          <th>Status</th>  
        </tr>  
      </thead>  
      <tbody id="orders-tbody"></tbody>  
    </table>  
  </div>  
</div>

  </div>    <!-- ORDER MODAL -->    <div class="modal-backdrop" id="order-modal">  
    <div class="modal">  
      <div class="modal-header">  
        <h3 id="modal-service-title">Place Order</h3>  
        <button class="btn-outline btn-sm" onclick="closeModal()">✕</button>  
      </div>  
      <div class="form-group">  
        <label>Your Name</label>  
        <input type="text" id="cust-name" placeholder="Full Name" />  
      </div>  
      <div class="form-group">  
        <label>WhatsApp / Phone Number</label>  
        <input type="text" id="cust-phone" placeholder="10-digit number" />  
      </div>  
      <div class="form-group">  
        <label>Raw Footage Link (Google Drive / WeTransfer)</label>  
        <input type="url" id="cust-link" placeholder="https://drive.google.com/..." />  
      </div>  
      <div class="form-group">  
        <label>Friend's Referral Code (Optional)</label>  
        <input type="text" id="cust-ref-code" placeholder="e.g., KART-4821" />  
      </div>  
      <div id="reward-check-msg" style="font-size: 0.85rem; color: var(--success); margin-bottom: 12px;"></div>  
      <div style="display: flex; justify-content: space-between; align-items: center; margin-top: 16px;">  
        <div>  
          <span style="color: var(--muted); font-size: 0.85rem;">Final Price:</span>  
          <div id="modal-final-price" style="font-size: 1.4rem; font-weight: 800;">₹0</div>  
        </div>  
        <button class="btn-primary" onclick="submitOrder()">Confirm Order</button>  
      </div>  
    </div>  
  </div>    <div id="toast"></div>    <script>  
    const defaultServices = [  
      { id: 1, name: "Basic Reel / Short Edit", cat: "Short-Form", price: 499, desc: "24h Delivery • Clean cuts, trending music sync & standard captions." },  
      { id: 2, name: "Pro Viral Reel (Hormozi Style)", cat: "Short-Form", price: 1499, desc: "48h Delivery • Hook editing, animated captions, zooms, SFX & color grade." },  
      { id: 3, name: "YouTube Long-Form (Up to 10 Min)", cat: "YouTube", price: 3499, desc: "3-4 Days • B-roll, pacing, audio cleanup, motion titles & sound design." },  
      { id: 4, name: "High-CTR YouTube Thumbnail", cat: "Graphic Design", price: 599, desc: "24h Delivery • Custom compositing, color pop & bold typography." },  
      { id: 5, name: "Monthly Creator Pack (10 Reels)", cat: "Retainer", price: 12999, desc: "Priority Delivery • 10 Pro Reels/month with consistent brand style." }  
    ];  
  
    let services = JSON.parse(localStorage.getItem('ke_services')) || defaultServices;  
    let orders = JSON.parse(localStorage.getItem('ke_orders')) || [];  
    let offerSettings = JSON.parse(localStorage.getItem('ke_offers')) || {  
      festActive: false,  
      festName: "Diwali Special",  
      festDiscount: 20,  
      referralRewardPct: 15  
    };  
    let referrals = JSON.parse(localStorage.getItem('ke_referrals')) || {};  
    let unreadNotifs = parseInt(localStorage.getItem('ke_unread') || '0');  
    let selectedService = null;  
  
    function saveState() {  
      localStorage.setItem('ke_services', JSON.stringify(services));  
      localStorage.setItem('ke_orders', JSON.stringify(orders));  
      localStorage.setItem('ke_offers', JSON.stringify(offerSettings));  
      localStorage.setItem('ke_referrals', JSON.stringify(referrals));  
      localStorage.setItem('ke_unread', unreadNotifs.toString());  
    }  
  
    function showToast(msg) {  
      const t = document.getElementById('toast');  
      t.innerText = msg;  
      t.style.display = 'block';  
      setTimeout(() => t.style.display = 'none', 3500);  
    }  
  
    function getDiscountedPrice(price) {  
      if (!offerSettings.festActive || !offerSettings.festDiscount) return price;  
      return Math.round(price * (1 - offerSettings.festDiscount / 100));  
    }  
  
    function renderStorefront() {  
      // Festival Banner  
      const banner = document.getElementById('festival-banner');  
      if (offerSettings.festActive && offerSettings.festDiscount > 0) {  
        banner.style.display = 'block';  
        banner.innerText = `🎉 ${offerSettings.festName.toUpperCase()}: Flat ${offerSettings.festDiscount}% OFF on all editing services!`;  
      } else {  
        banner.style.display = 'none';  
      }  
  
      // Dynamic Referral Banner Text  
      const pct = offerSettings.referralRewardPct;  
      document.getElementById('store-ref-heading').innerText = `🎁 Refer a Friend & Earn ${pct}% Off!`;  
      document.getElementById('store-ref-subtext').innerHTML =  
        `Share your unique referral code with friends. Once they complete their <strong>first order</strong>, you automatically unlock a <strong>${pct}% discount</strong> on your next edit!`;  
  
      // Services Grid  
      const grid = document.getElementById('services-grid');  
      grid.innerHTML = services.map(s => {  
        const finalPrice = getDiscountedPrice(s.price);  
        const priceHTML = offerSettings.festActive && offerSettings.festDiscount > 0  
          ? `<span class="price">₹${finalPrice}</span> <span class="old-price">₹${s.price}</span>`  
          : `<span class="price">₹${s.price}</span>`;  
        return `  
          <div class="card">  
            <div>  
              <span class="cat-tag">${s.cat}</span>  
              <h3>${s.name}</h3>  
              <p>${s.desc}</p>  
            </div>  
            <div>  
              <div class="price-row">${priceHTML}</div>  
              <button class="btn-primary" style="width:100%" onclick="openOrderModal(${s.id})">Order Now</button>  
            </div>  
          </div>  
        `;  
      }).join('');  
  
      // Notification Badge  
      const badge = document.getElementById('notif-badge');  
      badge.innerText = unreadNotifs;  
      badge.style.display = unreadNotifs > 0 ? 'inline-block' : 'none';  
    }  
  
    // Order Modal  
    function openOrderModal(serviceId) {  
      selectedService = services.find(s => s.id === serviceId);  
      document.getElementById('modal-service-title').innerText = `Order: ${selectedService.name}`;  
      document.getElementById('modal-final-price').innerText = `₹${getDiscountedPrice(selectedService.price)}`;  
      document.getElementById('reward-check-msg').innerText = '';  
      document.getElementById('order-modal').style.display = 'flex';  
    }  
  
    function closeModal() {  
      document.getElementById('order-modal').style.display = 'none';  
    }  
  
    document.getElementById('cust-phone').addEventListener('input', (e) => {  
      const phone = e.target.value.trim();  
      if (!selectedService) return;  
      let price = getDiscountedPrice(selectedService.price);  
      const pct = offerSettings.referralRewardPct;  
      if (referrals[phone] && referrals[phone].rewardsEarned > 0) {  
        price = Math.round(price * (1 - pct / 100));  
        document.getElementById('reward-check-msg').innerText = `✨ ${pct}% Referral Reward automatically applied!`;  
      } else {  
        document.getElementById('reward-check-msg').innerText = "";  
      }  
      document.getElementById('modal-final-price').innerText = `₹${price}`;  
    });  
  
    function submitOrder() {  
      const name = document.getElementById('cust-name').value.trim();  
      const phone = document.getElementById('cust-phone').value.trim();  
      const link = document.getElementById('cust-link').value.trim();  
      const usedRefCode = document.getElementById('cust-ref-code').value.trim().toUpperCase();  
  
      if (!name || !phone || !link) return alert("Please fill in Name, Phone, and Footage Link.");  
  
      let price = getDiscountedPrice(selectedService.price);  
      const pct = offerSettings.referralRewardPct;  
      let usedReward = false;  
  
      if (!referrals[phone]) {  
        referrals[phone] = { name, code: 'KART-' + Math.floor(1000 + Math.random() * 9000), rewardsEarned: 0, ordersCount: 0, uses: 0 };  
      }  
  
      if (referrals[phone].rewardsEarned > 0) {  
        price = Math.round(price * (1 - pct / 100));  
        referrals[phone].rewardsEarned -= 1;  
        usedReward = true;  
      }  
  
      let creditedReferrer = "";  
      if (referrals[phone].ordersCount === 0 && usedRefCode) {  
        for (const [refPhone, data] of Object.entries(referrals)) {  
          if (data.code === usedRefCode && refPhone !== phone) {  
            data.rewardsEarned += 1;  
            data.uses = (data.uses || 0) + 1;  
            creditedReferrer = usedRefCode;  
            break;  
          }  
        }  
      }  
      referrals[phone].ordersCount += 1;  
  
      const newOrder = {  
        id: 'ORD-' + Date.now().toString().slice(-5),  
        name, phone, link,  
        service: selectedService.name,  
        price,  
        refUsed: creditedReferrer || (usedReward ? `${pct}% Reward Used` : "-"),  
        status: "Pending"  
      };  
  
      orders.unshift(newOrder);  
      unreadNotifs += 1;  
      saveState();  
      closeModal();  
      renderStorefront();  
      renderAdmin();  
      showToast(`🔔 New Order ${newOrder.id} received! Your referral code: ${referrals[phone].code}`);  
    }  
  
    // Storefront Referral Hub  
    function checkOrCreateReferral() {  
      const phone = document.getElementById('ref-phone-input').value.trim();  
      if (!phone) return alert("Enter your phone number.");  
      if (!referrals[phone]) {  
        referrals[phone] = { name: "Customer", code: 'KART-' + Math.floor(1000 + Math.random() * 9000), rewardsEarned: 0, ordersCount: 0, uses: 0 };  
        saveState();  
      }  
      const r = referrals[phone];  
      document.getElementById('ref-result').innerHTML = `  
        Your Referral Code: <strong style="color:var(--accent); font-size:1.1rem;">${r.code}</strong> &nbsp;|&nbsp;  
        Available ${offerSettings.referralRewardPct}% Discounts: <strong style="color:var(--success);">${r.rewardsEarned}</strong>  
      `;  
    }  
  
    // Owner Desk Functions  
    function toggleAdminView() {  
      const store = document.getElementById('storefront-view');  
      const admin = document.getElementById('admin-view');  
      const isStoreVisible = store.style.display !== 'none';  
      store.style.display = isStoreVisible ? 'none' : 'block';  
      admin.style.display = isStoreVisible ? 'block' : 'none';  
      if (isStoreVisible) renderAdmin();  
    }  
  
    function openAdminOrders() {  
      document.getElementById('storefront-view').style.display = 'none';  
      document.getElementById('admin-view').style.display = 'block';  
      clearNotifications();  
      renderAdmin();  
    }  
  
    function clearNotifications() {  
      unreadNotifs = 0;  
      saveState();  
      renderStorefront();  
    }  
  
    function saveFestivalOffer(isActive) {  
      offerSettings.festActive = isActive;  
      offerSettings.festName = document.getElementById('fest-name').value.trim() || "Festival Sale";  
      offerSettings.festDiscount = parseInt(document.getElementById('fest-discount').value) || 0;  
      saveState();  
      renderStorefront();  
      showToast(isActive ? `Festival Offer "${offerSettings.festName}" Activated!` : "Festival Offer Turned Off.");  
    }  
  
    function saveReferralRewardPct() {  
      const val = parseInt(document.getElementById('ref-reward-pct').value);  
      if (!val || val < 1 || val > 75) return alert("Enter a valid percentage between 1 and 75.");  
      offerSettings.referralRewardPct = val;  
      saveState();  
      renderStorefront();  
      showToast(`Referral reward updated to ${val}% OFF!`);  
    }  
  
    function createCustomReferral() {  
      const name = document.getElementById('new-ref-name').value.trim() || "VIP Customer";  
      const phone = document.getElementById('new-ref-phone').value.trim();  
      let code = document.getElementById('new-ref-code').value.trim().toUpperCase().replace(/\s+/g, '');  
      const bonus = parseInt(document.getElementById('new-ref-bonus').value) || 0;  
  
      if (!phone) return alert("Please enter the customer's phone number.");  
      if (!code) code = 'KART-' + Math.floor(1000 + Math.random() * 9000);  
  
      // Check duplicate code  
      const duplicate = Object.entries(referrals).some(([p, d]) => d.code === code && p !== phone);  
      if (duplicate) return alert(`Code "${code}" is already assigned to another customer.`);  
  
      referrals[phone] = {  
        name,  
        code,  
        rewardsEarned: (referrals[phone]?.rewardsEarned || 0) + bonus,  
        ordersCount: referrals[phone]?.ordersCount || 0,  
        uses: referrals[phone]?.uses || 0  
      };  
  
      saveState();  
      renderAdmin();  
      document.getElementById('new-ref-name').value = '';  
      document.getElementById('new-ref-phone').value = '';  
      document.getElementById('new-ref-code').value = '';  
      document.getElementById('new-ref-bonus').value = '0';  
      showToast(`Referral code "${code}" created for ${name}!`);  
    }  
  
    function deleteReferral(phone) {  
      delete referrals[phone];  
      saveState();  
      renderAdmin();  
      showToast("Referral code removed.");  
    }  
  
    function addNewProduct() {  
      const name = document.getElementById('prod-name').value.trim();  
      const cat = document.getElementById('prod-cat').value.trim() || "Editing";  
      const price = parseInt(document.getElementById('prod-price').value);  
      const desc = document.getElementById('prod-desc').value.trim() || "Professional edit with fast delivery.";  
      if (!name || !price) return alert("Enter service name and price.");  
  
      services.push({ id: Date.now(), name, cat, price, desc });  
      saveState();  
      renderStorefront();  
      document.getElementById('prod-name').value = '';  
      document.getElementById('prod-price').value = '';  
      document.getElementById('prod-desc').value = '';  
      showToast(`Added "${name}" to the menu!`);  
    }  
  
    function updateOrderStatus(id, status) {  
      const order = orders.find(o => o.id === id);  
      if (order) { order.status = status; saveState(); }  
    }  
  
    function renderAdmin() {  
      document.getElementById('fest-name').value = offerSettings.festName;  
      document.getElementById('fest-discount').value = offerSettings.festDiscount;  
      document.getElementById('ref-reward-pct').value = offerSettings.referralRewardPct;  
  
      // Render Referral Codes Table  
      const refTbody = document.getElementById('referrals-tbody');  
      const refEntries = Object.entries(referrals);  
      if (refEntries.length === 0) {  
        refTbody.innerHTML = `<tr><td colspan="6" style="text-align:center; color:var(--muted);">No referral codes yet. Create one above!</td></tr>`;  
      } else {  
        refTbody.innerHTML = refEntries.map(([phone, r]) => `  
          <tr>  
            <td><strong style="color:var(--accent);">${r.code}</strong></td>  
            <td>${r.name || 'Customer'}</td>  
            <td>${phone}</td>  
            <td>${r.uses || 0}</td>  
            <td><strong style="color:var(--success);">${r.rewardsEarned}</strong> (${offerSettings.referralRewardPct}% off)</td>  
            <td><button class="btn-danger btn-sm" onclick="deleteReferral('${phone}')">Delete</button></td>  
          </tr>  
        `).join('');  
      }  
  
      // Render Orders Table  
      const tbody = document.getElementById('orders-tbody');  
      if (orders.length === 0) {  
        tbody.innerHTML = `<tr><td colspan="7" style="text-align:center; color:var(--muted);">No orders yet. Place a test order on the storefront!</td></tr>`;  
        return;  
      }  
      tbody.innerHTML = orders.map(o => `  
        <tr>  
          <td><strong>${o.id}</strong></td>  
          <td>${o.name}<br><small style="color:var(--muted)">${o.phone}</small></td>  
          <td>${o.service}</td>  
          <td><a href="${o.link}" target="_blank" style="color:var(--accent);">Open Link</a></td>  
          <td><strong>₹${o.price}</strong></td>  
          <td>${o.refUsed}</td>  
          <td>  
            <select onchange="updateOrderStatus('${o.id}', this.value)" style="width:auto; padding:6px;">  
              <option ${o.status==='Pending'?'selected':''}>Pending</option>  
              <option ${o.status==='In Progress'?'selected':''}>In Progress</option>  
              <option ${o.status==='Completed'?'selected':''}>Completed</option>  
            </select>  
          </td>  
        </tr>  
      `).join('');  
    }  
  
    renderStorefront();  
  </script>  </body>  
</html>  
