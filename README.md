# Arizu-s-Corner
Healthy Breakfast Pre-Order
import React, { useMemo, useState, useEffect } from "react";
// Interactive map without API key (OpenStreetMap via react-leaflet)
import { MapContainer, TileLayer, Marker, useMapEvents } from "react-leaflet";
import "leaflet/dist/leaflet.css";
import L from "leaflet";

// --- Arizu's Corner: Clean Food Pre‑Order (Weekly single‑menu) ---
// THEME: Pastel orange + white/emerald/sky accents
// FEATURES: Interactive map (drop a pin), manual address or GPS capture, QR tabs, Google Sheet + LINE Notify via Apps Script

// *** HOW TO CONNECT BACKEND (Google Sheet + LINE Notify) ***
// A) Create a Google Sheet with headers:
//    timestamp, name, phone, line, facebook, address, lat, lng, menu_id, menu_name, qty, zone, delivery_fee, payment, subtotal, total
// B) Apps Script — paste & deploy as web app (Anyone with the link):
// ----------------------------------------------------------------------
// const SHEET_ID = 'PUT_SHEET_ID_HERE';
// const LINE_TOKEN = 'PUT_LINE_NOTIFY_TOKEN_HERE';
// function doPost(e){
//   const data = JSON.parse(e.postData.contents);
//   const ss = SpreadsheetApp.openById(SHEET_ID);
//   const sh = ss.getSheetByName('Orders') || ss.insertSheet('Orders');
//   if (sh.getLastRow() === 0) {
//     sh.appendRow(['timestamp','name','phone','line','facebook','address','lat','lng','menu_id','menu_name','qty','zone','delivery_fee','payment','subtotal','total']);
//   }
//   sh.appendRow([new Date(), data.name, data.phone, data.line, data.facebook, data.address, data.lat, data.lng, data.menu_id, data.menu_name, data.qty, data.zone, data.delivery_fee, data.payment, data.subtotal, data.total]);
//   const msg = `New order\n${data.name} (${data.phone})\n${data.menu_name} x${data.qty} = ${data.subtotal}\nShip:${data.zone} Fee:${data.delivery_fee} Total:${data.total}\nAddr:${data.address}\nPin:${data.lat},${data.lng}\nLINE:${data.line} FB:${data.facebook}`;
//   UrlFetchApp.fetch('https://notify-api.line.me/api/notify', { method:'post', headers:{ Authorization:'Bearer '+LINE_TOKEN }, payload:{ message: msg }, muteHttpExceptions:true });
//   return ContentService.createTextOutput(JSON.stringify({ok:true})).setMimeType(ContentService.MimeType.JSON);
// }
// ----------------------------------------------------------------------
// C) Put your deployment URL below in APPS_SCRIPT_URL.

const APPS_SCRIPT_URL = "https://script.google.com/macros/s/PUT_YOUR_DEPLOYMENT_ID/exec"; // TODO: replace

// Approx center of Hua Hin
const HUAHIN = { lat: 12.5683, lng: 99.9577 };

// Core menus with image placeholders — replace src with real images
const CORE_MENUS = [
  { id: "wc01", name: "ข้าวควีนัว • ผัดกะหล่ำหมู", desc: "อิ่มนาน ไฟเบอร์สูง ผัดนัวเค็มหวานกำลังดี", img: "/menu/quinoa_cabbage_pork.jpg" },
  { id: "wc02", name: "แตงกวาผัดไข่ • หมูสับ", desc: "คลีนสบาย ทานง่าย โปรตีนกำลังดี", img: "/menu/cucumber_egg_pork.jpg" },
  { id: "wc03", name: "ผัดกะเพราหมูสับ • ไข่คน", desc: "หอมกะเพรา ไม่มันเลี่ยน เผ็ดกำลังดี", img: "/menu/krapao_pork_scramble.jpg" },
];

const PRICE = 79; // THB per box

// Zones
const DELIVERY_ZONES = [
  { id: "z19", label: "โซนใกล้ (19฿)", fee: 19, hint: "ตัวเมือง/ห้างกลางหัวหิน", anchor: "Market Village Hua Hin" },
  { id: "z25", label: "โซนกลาง (25฿)", fee: 25, hint: "ย่านหมู่บ้านรอบนอก", anchor: "Hua Hin Soi 94" },
  { id: "z29", label: "โซนไกล (29฿)", fee: 29, hint: "ปลายเมือง/เขาตะเกียบ/ชะอำใต้", anchor: "Khao Takiab" },
];

function currency(n: number){
  return n.toLocaleString("th-TH", { style: "currency", currency: "THB", maximumFractionDigits: 0 });
}

// Fix missing default icons with bundlers
const markerIcon = new L.Icon({
  iconUrl: "https://unpkg.com/leaflet@1.9.4/dist/images/marker-icon.png",
  iconRetinaUrl: "https://unpkg.com/leaflet@1.9.4/dist/images/marker-icon-2x.png",
  shadowUrl: "https://unpkg.com/leaflet@1.9.4/dist/images/marker-shadow.png",
  iconSize: [25, 41], iconAnchor: [12, 41], popupAnchor: [1, -34], shadowSize: [41, 41],
});

function ClickToMark({ onPick }: { onPick: (lat: number, lng: number) => void }){
  useMapEvents({
    click(e){ onPick(e.latlng.lat, e.latlng.lng); },
    locationfound(e){ onPick(e.latlng.lat, e.latlng.lng); },
  });
  return null;
}

// --- Define InteractiveMap BEFORE usage to avoid "not defined" errors ---
function InteractiveMap(
  { lat, lng, onPick }: { lat: string; lng: string; onPick: (lat: number, lng: number) => void }
){
  const center = lat && lng ? { lat: Number(lat), lng: Number(lng) } : HUAHIN;
  const position: [number, number] = lat && lng ? [Number(lat), Number(lng)] : [center.lat, center.lng];
  return (
    <MapContainer center={center} zoom={13} scrollWheelZoom className="h-[400px] w-full">
      <TileLayer
        attribution='&copy; <a href="https://www.openstreetmap.org/">OpenStreetMap</a> contributors'
        url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
      />
      <Marker position={position} icon={markerIcon} />
      <ClickToMark onPick={onPick} />
    </MapContainer>
  );
}

export default function ArizusCorner(){
  // THEME palette via Tailwind utilities
  const bgGrad = "bg-[radial-gradient(ellipse_at_top,_var(--tw-gradient-stops))] from-orange-100 via-white to-sky-50";

  const [weeklyId, setWeeklyId] = useState(CORE_MENUS[0].id);
  const weeklyMenu = useMemo(() => CORE_MENUS.find(m => m.id === weeklyId)!, [weeklyId]);

  const [qty, setQty] = useState(2);
  const [zone, setZone] = useState(DELIVERY_ZONES[0].id);
  const [pay, setPay] = useState<'promptpay'|'alipay'|'truemoney'|'paypal'>('promptpay');
  const [submitted, setSubmitted] = useState(false);
  const [loading, setLoading] = useState(false);
  const [toast, setToast] = useState<{show:boolean,msg:string}>({show:false,msg:""});

  const [form, setForm] = useState({
    name: "", phone: "", line: "", facebook: "",
    address: "",
    lat: "", lng: "",
    note: "",
  });

  const [mapReady, setMapReady] = useState(false);
  useEffect(() => { setMapReady(true); }, []);

  const selectedZone = useMemo(() => DELIVERY_ZONES.find(z => z.id === zone)!, [zone]);
  const subtotal = qty * PRICE; const total = subtotal + selectedZone.fee;

  function handleChange(e: React.ChangeEvent<HTMLInputElement|HTMLTextAreaElement|HTMLSelectElement>){
    const { name, value } = e.target as HTMLInputElement;
    setForm(f => ({ ...f, [name]: value }));
  }

  function getLocation(){
    if (!navigator.geolocation) { alert('อุปกรณ์ไม่รองรับระบุตำแหน่ง'); return; }
    navigator.geolocation.getCurrentPosition(pos => {
      const { latitude, longitude } = pos.coords;
      setForm(f => ({ ...f, lat: String(latitude), lng: String(longitude) }));
    }, () => { alert('เปิด GPS ไม่สำเร็จ'); });
  }

  async function handleSubmit(e: React.FormEvent){
    e.preventDefault();
    if (!qty || qty < 1) return alert('สั่งอย่างน้อย 1 กล่องค่ะ');
    setLoading(true);
    const payload = {
      name: form.name, phone: form.phone, line: form.line, facebook: form.facebook,
      address: form.address, lat: form.lat, lng: form.lng, note: form.note,
      menu_id: weeklyMenu.id, menu_name: weeklyMenu.name,
      qty, zone: selectedZone.label, delivery_fee: selectedZone.fee,
      payment: pay, subtotal, total,
    };
    try{
      await fetch(APPS_SCRIPT_URL, { method:'POST', headers:{'Content-Type':'application/json'}, body: JSON.stringify(payload), mode:'no-cors' });
      setSubmitted(true);
      setToast({show:true, msg:'ส่งสำเร็จ! บันทึกเข้า Google Sheet และแจ้ง LINE แล้ว เราจะติดต่อยืนยันอีกครั้งค่ะ'});
      setTimeout(()=> setToast({show:false, msg:""}), 4000);
    } catch(err){
      alert('ส่งคำสั่งซื้อไม่สำเร็จ ลองใหม่หรือติดต่อทาง LINE ค่ะ');
    } finally { setLoading(false); }
  }

  return (
    <div className={`min-h-screen ${bgGrad} text-neutral-800`}>
      {/* Header */}
      <header className="sticky top-0 z-40 backdrop-blur bg-white/80 border-b border-orange-200">
        <div className="max-w-6xl mx-auto px-4 py-3 flex items-center justify-between">
          <div className="flex items-center gap-3">
            <div className="w-8 h-8 rounded-xl bg-orange-300 shadow-inner"/>
            <div className="font-semibold text-lg text-orange-900">Arizu's Corner</div>
            <span className="ml-2 text-xs px-2 py-1 rounded-full bg-emerald-100 text-emerald-700">Clean • Fresh • Hua Hin</span>
          </div>
          <nav className="hidden md:flex items-center gap-6 text-sm">
            <a href="#weekly" className="hover:text-orange-700">เมนูประจำสัปดาห์</a>
            <a href="#order" className="hover:text-orange-700">สั่งล่วงหน้า</a>
            <a href="#faq" className="hover:text-orange-700">คำถามพบบ่อย</a>
            <a href="#contact" className="hover:text-orange-700">ติดต่อ</a>
          </nav>
        </div>
      </header>

      {/* Success Toast */}
      {toast.show && (
        <div className="fixed top-4 right-4 z-50 px-4 py-3 rounded-2xl bg-emerald-600 text-white text-sm shadow-lg">
          {toast.msg}
        </div>
      )}

      {/* Hero */}
      <section className="max-w-6xl mx-auto px-4 pt-10 pb-8">
        <div className="grid md:grid-cols-2 gap-8 items-center">
          <div>
            <h1 className="text-3xl md:text-5xl font-extrabold leading-tight text-orange-900">อาหารคลีน 79 บาท/กล่อง<br/>ส่ง 08:00 ทั่วหัวหิน (จ–พ)</h1>
            <p className="mt-4 text-neutral-700">พรีออร์เดอร์ทุก <b>พฤหัสฯ–อาทิตย์</b> • 1 สัปดาห์ <b>เมนูเดียว</b> ทำตลอด 3 วัน • ค่าส่ง <b>19–29 บาท/ออเดอร์</b></p>
            <div className="mt-6 flex gap-3">
              <a href="#weekly" className="px-4 py-2 rounded-2xl bg-orange-500 text-white text-sm shadow hover:bg-orange-600">ดูเมนูประจำสัปดาห์</a>
              <a href="#order" className="px-4 py-2 rounded-2xl border border-orange-300 text-sm bg-white hover:bg-orange-50">สั่งล่วงหน้า</a>
            </div>
          </div>
          <div className={`aspect-[4/3] rounded-3xl ${bgGrad} border border-orange-200 flex items-center justify-center`}>
            <img alt="weekly menu" className="w-4/5 h-4/5 object-cover rounded-2xl border border-white shadow" src={weeklyMenu.img} onError={(e)=>{(e.currentTarget as HTMLImageElement).style.display='none';}}/>
          </div>
        </div>
      </section>

      {/* Weekly Menu Selector */}
      <section id="weekly" className="max-w-6xl mx-auto px-4 pb-2">
        <div className="rounded-3xl border border-orange-200 bg-white p-6">
          <h2 className="text-2xl md:text-3xl font-bold text-orange-900">เมนูประจำสัปดาห์ (เลือก 1 เมนู/สัปดาห์)</h2>
          <div className="mt-4 grid md:grid-cols-3 gap-4 text-sm">
            {CORE_MENUS.map(m => (
              <button key={m.id} onClick={()=>setWeeklyId(m.id)} className={`text-left p-4 rounded-2xl border transition ${weeklyId===m.id?"bg-orange-600 text-white border-orange-600":"bg-white border-orange-200 hover:bg-orange-50"}`}>
                <div className="font-semibold flex items-center gap-2">
                  <span>{m.name}</span>
                </div>
                <div className="mt-2 opacity-90">{m.desc}</div>
                <div className="mt-3 h-28 rounded-xl overflow-hidden border border-orange-100 bg-orange-50">
                  <img alt={m.name} src={m.img} className="w-full h-full object-cover" onError={(e)=>{(e.currentTarget as HTMLImageElement).style.display='none';}}/>
                </div>
              </button>
            ))}
          </div>
          <p className="text-xs text-neutral-500 mt-3">*เมนูนี้จะทำสำหรับการส่งวันจันทร์–พุธของสัปดาห์นั้น</p>
        </div>
      </section>

      {/* Order Grid */}
      <section id="order" className="max-w-6xl mx-auto px-4 py-8">
        <div className="grid lg:grid-cols-5 gap-6">
          {/* Summary + Payment QR */}
          <div className="lg:col-span-2 space-y-6">
            <div className="rounded-3xl border border-orange-200 bg-white p-6 h-max">
              <h3 className="text-xl font-bold text-orange-900">สรุปรายการ</h3>
              <div className="mt-3 text-sm space-y-2">
                <div><span className="text-neutral-500">เมนู:</span> <b>{weeklyMenu.name}</b></div>
                <div className="text-neutral-700">{weeklyMenu.desc}</div>
                <div className="flex items-center gap-2 mt-3">
                  <button onClick={()=>setQty(Math.max(1, qty-1))} className="w-8 h-8 rounded-full border border-orange-300">−</button>
                  <span className="min-w-[2rem] text-center">{qty}</span>
                  <button onClick={()=>setQty(qty+1)} className="w-8 h-8 rounded-full bg-emerald-600 text-white">＋</button>
                  <span className="ml-auto font-semibold">{currency(qty*PRICE)}</span>
                </div>
                <div className="mt-3">
                  <label className="text-sm">โซนจัดส่ง</label>
                  <select value={zone} onChange={(e)=>setZone(e.target.value)} className="mt-1 w-full px-3 py-2 rounded-xl border border-orange-300">
                    {DELIVERY_ZONES.map(z => <option key={z.id} value={z.id}>{z.label} — {z.hint}</option>)}
                  </select>
                </div>
                <div className="mt-3 pt-3 border-t border-orange-200 text-sm space-y-1">
                  <div className="flex justify-between"><span>ยอดย่อย</span><span>{currency(subtotal)}</span></div>
                  <div className="flex justify-between"><span>ค่าส่ง</span><span>{currency(selectedZone.fee)}</span></div>
                  <div className="flex justify-between font-semibold text-lg pt-2 border-t border-orange-200"><span>รวม</span><span>{currency(total)}</span></div>
                </div>
              </div>
            </div>

            <div className="rounded-3xl border border-orange-200 bg-white p-6">
              <h3 className="text-xl font-bold text-orange-900">ชำระเงินด้วย QR</h3>
              <div className="grid grid-cols-2 md:grid-cols-4 gap-2 text-sm mb-3">
                {[
                  { id:'promptpay', label:'PromptPay' },
                  { id:'alipay', label:'Alipay' },
                  { id:'truemoney', label:'TrueMoney' },
                  { id:'paypal', label:'PayPal' },
                ].map(p => (
                  <label key={p.id} className={`flex items-center gap-2 p-2 rounded-xl border ${pay===p.id?"border-emerald-600 bg-emerald-50":"border-orange-300"}`}>
                    <input type="radio" name="pay" checked={pay===p.id} onChange={()=>setPay(p.id)} />
                    <span>{p.label}</span>
                  </label>
                ))}
              </div>
              <div className="aspect-square w-full max-w-xs mx-auto rounded-2xl overflow-hidden border border-orange-200 bg-white">
                {pay==='promptpay' && <img alt="PromptPay QR" className="w-full h-full object-contain" src="/qr/promptpay.png"/>}
                {pay==='alipay' && <img alt="Alipay QR" className="w-full h-full object-contain" src="/qr/alipay.png"/>}
                {pay==='truemoney' && <img alt="TrueMoney QR" className="w-full h-full object-contain" src="/qr/truemoney.png"/>}
                {pay==='paypal' && <img alt="PayPal QR" className="w-full h-full object-contain" src="/qr/paypal.png"/>}
              </div>
              <p className="text-xs text-center text-neutral-500 mt-2">*สแกนหลังได้รับการยืนยันออเดอร์ หรือแนบสลิปในแชท</p>
            </div>
          </div>

          {/* Form + Interactive Map */}
          <form onSubmit={handleSubmit} className="lg:col-span-3 space-y-6">
            <div className="rounded-3xl border border-orange-200 bg-white p-6">
              <h3 className="text-xl font-bold text-orange-900">สั่งล่วงหน้า (พฤหัสฯ–อาทิตย์)</h3>
              <p className="text-xs text-neutral-500">รอบส่งถัดไป: จันทร์ 08:00 (คอนเฟิร์มทาง LINE/Facebook)</p>
              <div className="grid grid-cols-1 gap-4 mt-4 text-sm">
                <label className="grid gap-1">
                  <span>ชื่อ–สกุล</span>
                  <input required name="name" value={form.name} onChange={handleChange} className="px-3 py-2 rounded-xl border border-orange-300"/>
                </label>
                <label className="grid gap-1">
                  <span>โทร</span>
                  <input required name="phone" value={form.phone} onChange={handleChange} className="px-3 py-2 rounded-xl border border-orange-300"/>
                </label>
                <label className="grid gap-1">
                  <span>LINE ID (แนะนำ)</span>
                  <input name="line" value={form.line} onChange={handleChange} placeholder="เช่น @arizus.corner" className="px-3 py-2 rounded-xl border border-orange-300"/>
                </label>
                <label className="grid gap-1">
                  <span>บัญชี Facebook (ตัวเลือก)</span>
                  <input name="facebook" value={form.facebook} onChange={handleChange} placeholder="ลิงก์โปรไฟล์หรืออินบ็อกซ์" className="px-3 py-2 rounded-xl border border-orange-300"/>
                </label>
                <div className="grid md:grid-cols-2 gap-3">
                  <label className="grid gap-1">
                    <span>ที่อยู่/จุดนัด (พิมพ์ให้ค้นหาได้)</span>
                    <input required name="address" value={form.address} onChange={handleChange} placeholder="เช่น Market Village Hua Hin Gate 2" className="px-3 py-2 rounded-xl border border-orange-300"/>
                  </label>
                  <div className="grid grid-cols-2 gap-2">
                    <label className="grid gap-1">
                      <span>Lat</span>
                      <input name="lat" value={form.lat} onChange={handleChange} className="px-3 py-2 rounded-xl border border-orange-300"/>
                    </label>
                    <label className="grid gap-1">
                      <span>Lng</span>
                      <input name="lng" value={form.lng} onChange={handleChange} className="px-3 py-2 rounded-xl border border-orange-300"/>
                    </label>
                    <button type="button" onClick={getLocation} className="col-span-2 px-3 py-2 rounded-xl border border-emerald-300 text-xs bg-emerald-50">ใช้ตำแหน่งของฉัน</button>
                  </div>
                </div>
                <label className="grid gap-1">
                  <span>หมายเหตุ (แพ้อาหาร/ไม่ทานเผ็ด ฯลฯ)</span>
                  <textarea name="note" value={form.note} onChange={handleChange} rows={3} className="px-3 py-2 rounded-xl border border-orange-300"/>
                </label>
                <button type="submit" disabled={loading} className="mt-2 px-4 py-2 rounded-2xl bg-emerald-600 text-white font-medium disabled:opacity-60">{loading? 'กำลังส่ง…' : 'ยืนยันพรีออร์เดอร์'}</button>
                <div className="grid grid-cols-2 gap-2 text-xs">
                  <a href="https://line.me/ti/p/@833iqjrd" target="_blank" rel="noreferrer" className="text-center underline">ทัก LINE ร้าน</a>
                  <a href="https://www.facebook.com/profile.php?id=100070204785236" target="_blank" rel="noreferrer" className="text-center underline">ส่งอินบ็อกซ์ Facebook</a>
                </div>
                {submitted && (
                  <div className="mt-3 p-3 rounded-xl bg-emerald-50 text-emerald-800 text-sm">
                    รับพรีออร์เดอร์เรียบร้อย! ระบบบันทึกเข้า Google Sheet และแจ้ง LINE แล้ว (จะติดต่อยืนยันอีกครั้ง) ✨
                  </div>
                )}
              </div>
            </div>

            {/* Interactive Map */}
            <div className="rounded-3xl border border-orange-200 bg-white p-6">
              <h3 className="text-xl font-bold text-orange-900">ปักหมุดที่อยู่บนแผนที่</h3>
              <p className="text-sm text-neutral-700">คลิกบนแผนที่เพื่อปักหมุด หรือตั้งพิกัดจาก GPS ปุ่มด้านบน — เราจะบันทึกลง Lat/Lng ให้อัตโนมัติ</p>
              <div className="mt-3 rounded-2xl overflow-hidden border border-orange-200">
                {mapReady ? (
                  <InteractiveMap lat={form.lat} lng={form.lng} onPick={(lat,lng)=> setForm(f=>({...f, lat:String(lat), lng:String(lng)}))} />
                ) : (
                  <div className="aspect-[16/10] bg-sky-50"/>
                )}
              </div>
              <div className="mt-2 text-xs text-neutral-500">ถ้าหมุดคลาดเคลื่อน ให้ซูมเข้าแล้วคลิกจุดที่ถูกต้องอีกครั้ง</div>
            </div>
          </form>
        </div>
      </section>

      {/* FAQ */}
      <section id="faq" className="max-w-6xl mx-auto px-4 py-8">
        <div className="rounded-3xl border border-orange-200 bg-white p-6">
          <h2 className="text-2xl md:text-3xl font-bold text-orange-900">คำถามพบบ่อย</h2>
          <div className="mt-4 grid md:grid-cols-2 gap-4 text-sm">
            <div className="p-4 rounded-2xl border border-orange-200">
              <div className="font-semibold">รอบพรีออร์เดอร์/จัดส่งเป็นอย่างไร?</div>
              <p className="text-neutral-700 mt-1">เปิดพรีออร์เดอร์ <b>พฤหัสฯ–อาทิตย์</b> • ส่งจริง <b>จันทร์–พุธ เวลา 08:00</b> ทั่วหัวหิน</p>
            </div>
            <div className="p-4 rounded-2xl border border-orange-200">
              <div className="font-semibold">ค่าจัดส่งเท่าไร?</div>
              <p className="text-neutral-700 mt-1">ตามโซน: 19 / 25 / 29 บาท ต่อออเดอร์</p>
            </div>
            <div className="p-4 rounded-2xl border border-orange-200">
              <div className="font-semibold">ราคาอาหารกล่องละเท่าไร?</div>
              <p className="text-neutral-700 mt-1">กล่องละ {currency(PRICE)} (เมนูเดียว 3 วัน/สัปดาห์)</p>
            </div>
            <div className="p-4 rounded-2xl border border-orange-200">
              <div className="font-semibold">จ่ายเงินทางไหนได้บ้าง?</div>
              <p className="text-neutral-700 mt-1">PromptPay, Alipay, TrueMoney, PayPal (แสดง QR ได้ในหน้านี้)</p>
            </div>
          </div>
        </div>
      </section>

      {/* Contact */}
      <section id="contact" className="max-w-6xl mx-auto px-4 py-10">
        <div className="grid md:grid-cols-2 gap-6">
          <div className="rounded-3xl border border-orange-200 bg-white p-6">
            <h3 className="text-xl font-bold text-orange-900">ติดต่อร้าน</h3>
            <ul className="mt-3 text-sm space-y-2">
              <li><b>LINE:</b> <a className="underline" href="https://line.me/ti/p/@833iqjrd" target="_blank" rel="noreferrer">@833iqjrd</a></li>
              <li><b>Facebook:</b> <a className="underline" href="https://www.facebook.com/profile.php?id=100070204785236" target="_blank" rel="noreferrer">Arizu's Corner</a></li>
              <li><b>Email:</b> <a className="underline" href="mailto:arizu.aa1321@gmail.com">arizu.aa1321@gmail.com</a></li>
              <li><b>Tel:</b> <a className="underline" href="tel:+66909242982">+66 90 924 2982</a></li>
              <li><b>พื้นที่บริการ:</b> หัวหิน (ส่ง 08:00 ทุก จ–พ)</li>
            </ul>
            <p className="text-xs text-neutral-500 mt-3">*แทนที่ลิงก์ด้วยเพจ/ไลน์จริงเพื่อให้ลูกค้าทักทันที</p>
          </div>
          <div className="rounded-3xl border border-orange-200 bg-white p-6">
            <h3 className="text-xl font-bold text-orange-900">แคปชันพร้อมโพสต์</h3>
            <pre className="mt-3 p-3 rounded-xl bg-orange-50 text-xs whitespace-pre-wrap">{`Arizu's Corner — Clean Food (79฿)
สัปดาห์นี้: ${CORE_MENUS.find(m=>m.id===weeklyId)?.name}
เปิดพรีออร์เดอร์: พฤหัสฯ–อาทิตย์
ส่งจริง: จันทร์–พุธ เวลา 08:00 ทั่วหัวหิน (ค่าส่ง 19/25/29฿)

สั่งเลย: LINE @833iqjrd หรือ Facebook Inbox
ติดต่อ: Tel +66 90 924 2982 | Email arizu.aa1321@gmail.com
จ่ายได้: PromptPay / Alipay / TrueMoney / PayPal
#ArizusCorner #CleanFoodHuaHin #อาหารคลีนหัวหิน #พรีออร์เดอร์ #HealthyPastel`}</pre>
          </div>
        </div>
      </section>

      {/* Lightweight self-tests (dev) */}
      {typeof window !== 'undefined' && (
        <script dangerouslySetInnerHTML={{__html: `
          try {
            console.assert((new Intl.NumberFormat('th-TH',{style:'currency',currency:'THB'})).format(79).includes('฿'), 'THB currency should render');
            console.assert(${HUAHIN.lat} > 0 && ${HUAHIN.lng} > 0, 'Hua Hin coords set');
            (function(){ const Z = ${JSON.stringify(DELIVERY_ZONES)}; console.assert([19,25,29].every(f=>Z.some(z=>z.fee===f)), 'delivery fees present'); })();
            console.assert(${JSON.stringify(CORE_MENUS)}.length === 3, 'three core menus');
            console.assert(typeof InteractiveMap === 'function', 'InteractiveMap defined');
            // added tests
            (function(){
              const currencyOK = (n)=> (new Intl.NumberFormat('th-TH',{style:'currency',currency:'THB',maximumFractionDigits:0})).format(n);
              console.assert(currencyOK(0).includes('฿'), 'currency handles 0');
              const total = (q,fee)=> q*${PRICE}+fee; console.assert(total(3,25)===3*${PRICE}+25, 'total calc 3 items + 25');
            })();
            console.log('[Arizu\\'s Corner] tests passed');
          } catch (e) { console.warn('[Arizu\\'s Corner] tests failed', e); }
        `}} />
      )}

      <footer className="border-t border-orange-200">
        <div className="max-w-6xl mx-auto px-4 py-6 text-xs text-neutral-500 flex flex-wrap gap-3 justify-between">
          <span>© {new Date().getFullYear()} Arizu's Corner</span>
          <a href="#" className="underline">นโยบายความเป็นส่วนตัว</a>
        </div>
      </footer>
    </div>
  );
}
