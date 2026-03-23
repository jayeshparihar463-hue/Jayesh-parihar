# Jayesh-parihar
Building materials 
<!DOCTYPE html>
<html>
<head>
  <title>श्री राम बिल्डिंग मटेरियल (परिहार)</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body { font-family: Arial; margin:0; background:#f5f5f5; text-align:center; }
    header { background:#2e7d32; color:white; padding:15px; font-size:20px; }
    .product { background:white; margin:10px; padding:15px; border-radius:10px; box-shadow:0 0 5px rgba(0,0,0,0.2);}
    input, select { padding:8px; width:80%; margin-top:5px; }
    button { background:green; color:white; padding:10px; border:none; margin-top:10px; width:90%; border-radius:5px; cursor:pointer;}
    .total { margin-top:5px; font-weight:bold; }
    .editable { outline:none; border-radius:3px; }
    .edit-mode { border:1px dashed red; }
    @media(max-width:600px){ input, select, button{width:95%;} }
  </style>
</head>
<body>

<header class="editable" id="siteHeader">
  श्री राम बिल्डिंग मटेरियल (परिहार)<br>📍 कैट रोड, इंदौर
</header>

<!-- ADMIN BUTTONS -->
<button onclick="enableEdit()" style="position:fixed;top:10px;right:10px;background:red;z-index:1000;">Edit</button>
<button onclick="saveData()" style="position:fixed;top:50px;right:10px;background:green;z-index:1000;">Save</button>
<button onclick="changePassword()" style="position:fixed;top:90px;right:10px;background:orange;z-index:1000;">Change Password</button>

<div id="productsContainer"></div>

<footer class="editable" id="siteFooter" style="padding:10px;background:#ddd;margin-top:20px;">
  📞 8103166998
</footer>

<script>
// ===== DATA =====
let products = [
  {name:"सीमेंट", id:"cement", type:"select", options:[{name:"JK सुपर", price:290},{name:"Ultratech", price:300},{name:"Wonder", price:295}]},
  {name:"लाल ईंट", id:"brick", price:9},
  {name:"रेत (मीटर)", id:"sand", price:2500},
  {name:"गिट्टी (मीटर)", id:"gitti", price:750},
  {name:"धूल चूरी (मीटर)", id:"dust", price:850},
  {name:"JCB किराया (घंटा)", id:"jcb", price:1050},
  {name:"मुरम (मीटर)", id:"moram", price:380},
  {name:"M-Sand (मीटर)", id:"msand", price:1400},
  {name:"मालवा (ट्रक)", id:"malava", price:2250},
  {name:"काली मिट्टी", id:"soil", price:3000}
];

// ===== PASSWORD =====
let adminPassword = localStorage.getItem("adminPassword") || "1234";
let isEdit = false;

// ===== RENDER PRODUCTS =====
function renderProducts(){
  let container = document.getElementById("productsContainer");
  container.innerHTML = "";
  products.forEach(p=>{
    let html = `<div class="product">
      <h3 class="editable product-name" data-id="${p.id}">${p.name}</h3>`;
    if(p.type === "select"){
      html += `<select id="${p.id}Select">`;
      p.options.forEach((o,index)=>{
        html += `<option value="${index}">${o.name} (₹${o.price})</option>`;
      });
      html += `</select>`;
      html += `<input type="number" id="${p.id}Qty" placeholder="मात्रा">`;
      html += `<div class="total" id="${p.id}Total"></div>`;
      html += `<button onclick="orderProduct('${p.id}')">WhatsApp पर ऑर्डर</button>`;
      html += `<button onclick="editCementOption('${p.id}')" style="background:#007bff;margin-top:5px;">Edit Brands</button>`;
    } else {
      html += `<p class="editable product-price" data-id="${p.id}">₹${p.price}</p>`;
      html += `<input type="number" id="${p.id}Qty" placeholder="मात्रा">`;
      html += `<div class="total" id="${p.id}Total"></div>`;
      html += `<button onclick="orderProduct('${p.id}')">ऑर्डर करें</button>`;
    }
    html += `</div>`;
    container.innerHTML += html;
  });
}

// ===== ORDER =====
function orderProduct(id){
  let product = products.find(p=>p.id===id);
  let qty = document.getElementById(id+"Qty").value;
  if(qty=="" || qty<=0){ alert("मात्रा डालें"); return; }
  let price, name;
  if(product.type==="select"){
    let sel = document.getElementById(id+"Select");
    let opt = product.options[sel.value];
    price = opt.price;
    name = opt.name;
  } else {
    price = parseFloat(document.querySelector(`.product-price[data-id="${id}"]`).innerText.replace("₹",""));
    name = document.querySelector(`.product-name[data-id="${id}"]`).innerText;
  }
  let total = qty*price;
  let msg = `नमस्ते,
प्रोडक्ट: ${name}
मात्रा: ${qty}
रेट: ₹${price}
कुल: ₹${total}`;
  let url = `https://wa.me/918103166998?text=${encodeURIComponent(msg)}`;
  window.open(url);
}

// ===== LIVE TOTAL =====
document.addEventListener("input", function(e){
  let id = e.target.id.replace("Qty","");
  let qty = e.target.value;
  let product = products.find(p=>p.id===id);
  if(!product) return;
  let price = product.type==="select"? product.options[document.getElementById(id+"Select").value].price : parseFloat(document.querySelector(`.product-price[data-id="${id}"]`).innerText.replace("₹",""));
  let total = qty*price;
  let el = document.getElementById(id+"Total");
  if(el) el.innerText = qty ? "कुल: ₹"+total : "";
});

// ===== EDIT MODE =====
function enableEdit(){
  let pass = prompt("Enter Admin Password");
  if(pass===adminPassword){
    isEdit = true;
    alert("Edit Mode ON");
    document.querySelectorAll(".editable").forEach(el=>el.classList.add("edit-mode"));
    document.querySelectorAll(".product-name, .product-price").forEach(el=>el.contentEditable=true);
  } else { alert("Wrong Password"); }
}

// ===== SAVE DATA =====
function saveData(){
  if(!isEdit){ alert("Edit Mode ON karo pehle"); return; }
  products.forEach(p=>{
    if(p.type!=="select"){
      let nameEl = document.querySelector(`.product-name[data-id="${p.id}"]`);
      let priceEl = document.querySelector(`.product-price[data-id="${p.id}"]`);
      if(nameEl) p.name = nameEl.innerText;
      if(priceEl) p.price = parseFloat(priceEl.innerText.replace("₹","")) || p.price;
    }
  });
  localStorage.setItem("websiteData", document.body.innerHTML);
  alert("Saved! Reload page to see changes");
}

// ===== LOAD DATA =====
window.onload = function(){
  let saved = localStorage.getItem("websiteData");
  if(saved){ document.body.innerHTML = saved; renderProducts(); }
  else renderProducts();
}

// ===== CEMENT OPTIONS EDITOR =====
function editCementOption(id){
  if(!isEdit){ alert("Edit Mode ON karo pehle"); return; }
  let product = products.find(p=>p.id===id);
  let newBrand = prompt("Enter brand name or leave empty to skip");
  let newPrice = prompt("Enter price for this brand");
  if(newBrand && newPrice){ product.options.push({name:newBrand, price:parseFloat(newPrice)}); renderProducts(); }
}

// ===== CHANGE PASSWORD =====
function changePassword(){
  let pass = prompt("Enter current admin password");
  if(pass===adminPassword){
    let confirmWhatsApp = confirm("Password change ke liye WhatsApp confirmation chahiye?");
    if(confirmWhatsApp){
      let url = "https://wa.me/918103166998?text=" + encodeURIComponent("मैं अपना admin password बदलना चाहता हूँ।");
      window.open(url);
    }
    let newPass = prompt("Enter new admin password");
    if(newPass){ adminPassword = newPass; localStorage.setItem("adminPassword", adminPassword); alert("Password updated!"); }
  } else { alert("Wrong Password"); }
}
</script>
</body>
</html>
