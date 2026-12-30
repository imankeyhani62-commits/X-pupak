# X-pupak

<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>پوپک ۴۰۱</title>
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;600;700&display=swap" rel="stylesheet"/>
<style>
:root{--navy:#102B50;--gold:#D6A64F;--bg:#F4F6FA;--text:#243247;--err:#c0392b;--muted:#6b7a90;--bd:#e2e8f0;--sw:240px}
*{box-sizing:border-box;margin:0;padding:0}html{direction:rtl}
body{font-family:Vazirmatn,Tahoma,sans-serif;background:var(--bg);color:var(--text);min-height:100vh}
button,input,select{font-family:inherit}
.login{min-height:100vh;display:grid;place-items:center;background:linear-gradient(160deg,#102B50,#173D68);padding:1rem}
.card{background:#fff;width:min(380px,100%);border-radius:14px;padding:1.75rem;box-shadow:0 16px 40px rgba(0,0,0,.25)}
.card h1{color:var(--navy);font-size:1.3rem}
.mark{width:44px;height:44px;border-radius:10px;background:linear-gradient(135deg,var(--gold),#b8893a);display:grid;place-items:center;font-weight:700;color:var(--navy)}
.shell{display:none;min-height:100vh}.shell.on{display:flex}
.side{width:var(--sw);background:var(--navy);color:#fff;position:fixed;top:0;right:0;bottom:0;overflow:auto;z-index:100}
.brand{padding:1rem;border-bottom:1px solid rgba(255,255,255,.1);display:flex;gap:.6rem;align-items:center}
.nav{list-style:none;padding:.4rem}
.nav button{display:block;width:100%;text-align:right;padding:.45rem .7rem;border:none;background:none;color:#eee;border-radius:8px;cursor:pointer;font-size:.86rem}
.nav button.on,.nav button:hover{background:rgba(214,166,79,.25)}
.main{flex:1;margin-right:var(--sw)}
.top{height:52px;background:#fff;border-bottom:1px solid var(--bd);display:flex;align-items:center;justify-content:space-between;padding:0 1rem;position:sticky;top:0}
.ct{padding:1rem}
.menu{display:none;border:none;background:none;font-size:1.3rem;cursor:pointer}
.row{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:.7rem;margin-bottom:1rem}
.stat{background:#fff;border:1px solid var(--bd);border-radius:10px;padding:.9rem}
.stat.a{border-top:3px solid var(--gold)}
.stat .l{font-size:.75rem;color:var(--muted)}.stat .v{font-size:1.15rem;font-weight:700;color:var(--navy)}
.box{background:#fff;border:1px solid var(--bd);border-radius:10px;margin-bottom:1rem;overflow:hidden}
.bh{padding:.7rem 1rem;border-bottom:1px solid var(--bd);font-weight:600;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:.4rem}
.bb{padding:.9rem}.tw{overflow-x:auto}
table.d{width:100%;border-collapse:collapse;font-size:.84rem}
table.d th,table.d td{padding:.5rem .6rem;text-align:right;border-bottom:1px solid var(--bd)}
table.d th{background:#f8fafc}
.btn{padding:.38rem .75rem;border-radius:8px;border:none;cursor:pointer;font-size:.84rem}
.bp{background:var(--navy);color:#fff}.bg{background:var(--gold);color:var(--navy)}
.bo{background:#fff;border:1px solid var(--bd)}.bd{background:#fdecea;color:var(--err)}.bs{padding:.22rem .5rem;font-size:.76rem}
.fg{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:.7rem}
.fg label{display:block;font-size:.75rem;color:var(--muted);margin-bottom:.15rem}
.fg input,.fg select{width:100%;padding:.4rem .55rem;border:1px solid var(--bd);border-radius:8px}
.empty{text-align:center;padding:1.4rem;color:var(--muted)}.err{color:var(--err);font-size:.84rem;margin-top:.35rem}
.hid{display:none!important}.hint{font-size:.76rem;color:var(--muted);margin-top:.5rem}
.toast{position:fixed;bottom:1rem;left:50%;transform:translateX(-50%);background:var(--navy);color:#fff;padding:.55rem 1rem;border-radius:8px;display:none;z-index:999}
.toast.on{display:block}
@media(max-width:900px){.side{transform:translateX(100%)}.side.open{transform:translateX(0)}.main{margin-right:0}.menu{display:block}}
</style>
</head>
<body>
<div class="login" id="login">
<form class="card" id="lf">
<div style="display:flex;gap:.7rem;align-items:center;margin-bottom:.4rem">
<div class="mark">P401</div>
<div><h1>پوپک ۴۰۱</h1><p class="hint">نسخه آزمایشی مرورگر</p></div>
</div>
<div style="margin-bottom:.8rem"><label class="hint">نام کاربری</label><input id="u" value="admin" required style="width:100%;padding:.4rem;border:1px solid var(--bd);border-radius:8px"/></div>
<div style="margin-bottom:.9rem"><label class="hint">رمز عبور</label><input id="p" type="password" value="admin123" required style="width:100%;padding:.4rem;border:1px solid var(--bd);border-radius:8px"/></div>
<p id="le" class="err hid"></p>
<button class="btn bp" style="width:100%" type="submit">ورود</button>
<p class="hint">admin / admin123</p>
</form>
</div>
<div class="shell" id="shell">
<aside class="side" id="side">
<div class="brand"><div class="mark" style="width:36px;height:36px;font-size:.7rem">P401</div><div><b>پوپک ۴۰۱</b></div></div>
<ul class="nav" id="nav"></ul>
</aside>
<div class="main">
<div class="top">
<div style="display:flex;gap:.5rem;align-items:center"><button type="button" class="menu" id="mt">☰</button><b id="pt">داشبورد</b></div>
<button type="button" class="btn bo bs" id="out">خروج</button>
</div>
<div class="ct" id="ct"></div>
</div>
</div>
<div class="toast" id="toast"></div>
<script>
(function(){
var M=[{id:"d",t:"داشبورد"},{id:"p",t:"پروژه‌ها"},{id:"w",t:"نیروها"},{id:"l",t:"کارکرد"},{id:"pay",t:"پرداخت"},{id:"e",t:"هزینه/درآمد"},{id:"c",t:"صندوق"},{id:"ch",t:"چک"},{id:"pu",t:"خرید"},{id:"v",t:"فروشنده"},{id:"r",t:"گزارش"},{id:"s",t:"پشتیبان"}];
var K="pupak401_v3",S="pupak401_s3";
function uid(){return "i"+Date.now().toString(36)+Math.random().toString(36).slice(2,6)}
function def(){return{projects:[],workers:[],logs:[],adv:[],pays:[],exp:[],inc:[],acc:[{id:"cash",name:"صندوق",bal:0},{id:"bank",name:"بانک",bal:0}],tx:[],checks:[],vendors:[],buys:[]}}
function load(){try{var x=localStorage.getItem(K);return x?Object.assign(def(),JSON.parse(x)):def()}catch(e){return def()}}
function save(){localStorage.setItem(K,JSON.stringify(DB))}
var DB=load();
function mon(n){return Math.round(+n||0).toLocaleString("en-US")+" ریال"}
function toast(m){var e=document.getElementById("toast");e.textContent=m;e.className="toast on";setTimeout(function(){e.className="toast"},1800)}
function num(s){var n=Number(String(s||"").replace(/[,\s]/g,""));if(!isFinite(n)||n<0||!Number.isInteger(n))throw new Error("مبلغ نامعتبر");return n}
function esc(s){return String(s==null?"":s).replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;").replace(/"/g,"&quot;")}
function empty(n){return '<tr><td colspan="'+n+'" class="empty">اطلاعاتی نیست</td></tr>'}
function po(){return DB.projects.map(function(p){return '<option value="'+p.id+'">'+esc(p.code)+' - '+esc(p.name)+'</option>'}).join("")}
function wo(){return DB.workers.map(function(w){return '<option value="'+w.id+'">'+esc(w.code)+' - '+esc(w.fn)+' '+esc(w.ln)+'</option>'}).join("")}
function pageD(){
var cash=DB.acc.reduce(function(s,a){return s+a.bal},0);
var debt=DB.buys.reduce(function(s,b){return s+Math.max(0,b.total-b.paid)},0);
var inc=DB.inc.reduce(function(s,i){return s+i.amt},0);
var rows=DB.projects.length?DB.projects.map(function(p){return '<tr><td>'+esc(p.code)+'</td><td>'+esc(p.name)+'</td><td>'+mon(p.amt)+'</td></tr>'}).join(""):empty(3);
return '<div class="row"><div class="stat a"><div class="l">موجودی</div><div class="v">'+mon(cash)+'</div></div><div class="stat"><div class="l">پروژه</div><div class="v">'+DB.projects.length+'</div></div><div class="stat"><div class="l">بدهی خرید</div><div class="v">'+mon(debt)+'</div></div><div class="stat"><div class="l">درآمد</div><div class="v">'+mon(inc)+'</div></div></div><div class="box"><div class="bh">پروژه‌ها <button type="button" class="btn bp bs" data-g="p">ثبت</button></div><div class="tw"><table class="d"><thead><tr><th>کد</th><th>نام</th><th>مبلغ</th></tr></thead><tbody>'+rows+'</tbody></table></div></div>';
}
function pageP(){
var rows=DB.projects.length?DB.projects.map(function(p){return '<tr><td>'+esc(p.code)+'</td><td>'+esc(p.name)+'</td><td>'+mon(p.amt)+'</td><td><button type="button" class="btn bd bs" data-dp="'+p.id+'">حذف</button></td></tr>'}).join(""):empty(4);
return '<div class="box"><div class="bh">ثبت پروژه</div><div class="bb"><form id="fp" class="fg"><div><label>کد</label><input name="code" required/></div><div><label>نام</label><input name="name" required/></div><div><label>شهر</label><input name="city"/></div><div><label>مبلغ ریال</label><input name="amt" required inputmode="numeric"/></div><div style="display:flex;align-items:flex-end"><button class="btn bg" type="submit">ذخیره</button></div></form><p id="ep" class="err hid"></p></div></div><div class="box"><div class="bh">فهرست</div><div class="tw"><table class="d"><thead><tr><th>کد</th><th>نام</th><th>مبلغ</th><th></th></tr></thead><tbody>'+rows+'</tbody></table></div></div>';
}
function pageW(){
var rows=DB.workers.length?DB.workers.map(function(w){return '<tr><td>'+esc(w.code)+'</td><td>'+esc(w.fn)+' '+esc(w.ln)+'</td><td>'+mon(w.wage)+'</td><td><button type="button" class="btn bd bs" data-dw="'+w.id+'">حذف</button></td></tr>'}).join(""):empty(4);
return '<div class="box"><div class="bh">ثبت نیرو</div><div class="bb"><form id="fw" class="fg"><div><label>کد</label><input name="code" required/></div><div><label>نام</label><input name="fn" required/></div><div><label>نام خانوادگی</label><input name="ln" required/></div><div><label>نرخ ریال</label><input name="wage" required inputmode="numeric"/></div><div style="display:flex;align-items:flex-end"><button class="btn bg" type="submit">ذخیره</button></div></form><p id="ew" class="err hid"></p></div></div><div class="box"><div class="bh">فهرست</div><div class="tw"><table class="d"><thead><tr><th>کد</th><th>نام</th><th>نرخ</th><th></th></tr></thead><tbody>'+rows+'</tbody></table></div></div>';
}
function pageL(){
var rows=DB.logs.length?DB.logs.slice().reverse().map(function(x){var w=DB.workers.find(function(z){return z.id===x.wid});return '<tr><td>'+esc(x.date)+'</td><td>'+(w?esc(w.fn+' '+w.ln):'-')+'</td><td>'+x.qty+'</td><td>'+mon(x.amt)+'</td><td><button type="button" class="btn bd bs" data-dl="'+x.id+'">حذف</button></td></tr>'}).join(""):empty(5);
return '<div class="box"><div class="bh">ثبت کارکرد</div><div class="bb"><form id="fl" class="fg"><div><label>پروژه</label><select name="pid" required><option value="">...</option>'+po()+'</select></div><div><label>نیرو</label><select name="wid" required><option value="">...</option>'+wo()+'</select></div><div><label>تاریخ</label><input name="date" required placeholder="1404/10/08"/></div><div><label>مقدار</label><input name="qty" type="number" step="0.01" value="1" required/></div><div><label>نرخ</label><input name="rate" required inputmode="numeric"/></div><div style="display:flex;align-items:flex-end"><button class="btn bg" type="submit">ثبت</button></div></form><p id="el" class="err hid"></p></div></div><div class="box"><div class="bh">لیست</div><div class="tw"><table class="d"><thead><tr><th>تاریخ</th><th>نیرو</th><th>مقدار</th><th>مبلغ</th><th></th></tr></thead><tbody>'+rows+'</tbody></table></div></div>';
}
function pagePay(){
var body="";
DB.adv.slice().reverse().forEach(function(a){var w=DB.workers.find(function(z){return z.id===a.wid});body+='<tr><td>مساعده</td><td>'+esc(a.date)+'</td><td>'+(w?esc(w.fn+' '+w.ln):'-')+'</td><td>'+mon(a.amt)+'</td></tr>'});
DB.pays.slice().reverse().forEach(function(a){var w=DB.workers.find(function(z){return z.id===a.wid});body+='<tr><td>پرداخت</td><td>'+esc(a.date)+'</td><td>'+(w?esc(w.fn+' '+w.ln):'-')+'</td><td>'+mon(a.amt)+'</td></tr>'});
if(!body)body=empty(4);
var bal="";
DB.workers.forEach(function(w){var work=DB.logs.filter(function(l){return l.wid===w.id}).reduce(function(s,l){return s+l.amt},0);var ad=DB.adv.filter(function(a){return a.wid===w.id}).reduce(function(s,a){return s+a.amt},0);var py=DB.pays.filter(function(a){return a.wid===w.id}).reduce(function(s,a){return s+a.amt},0);bal+='<tr><td>'+esc(w.fn)+' '+esc(w.ln)+'</td><td>'+mon(work)+'</td><td>'+mon(ad)+'</td><td>'+mon(py)+'</td><td><b>'+mon(work-ad-py)+'</b></td></tr>'});
if(!bal)bal=empty(5);
return '<div class="box"><div class="bh">ثبت</div><div class="bb"><form id="fpay" class="fg"><div><label>نوع</label><select name="k"><option value="a">مساعده</option><option value="p">پرداخت</option></select></div><div><label>نیرو</label><select name="wid" required><option value="">...</option>'+wo()+'</select></div><div><label>تاریخ</label><input name="date" required/></div><div><label>مبلغ</label><input name="amt" required inputmode="numeric"/></div><div style="display:flex;align-items:flex-end"><button class="btn bg" type="submit">ثبت</button></div></form><p id="epay" class="err hid"></p></div></div><div class="box"><div class="bh">مانده</div><div class="tw"><table class="d"><thead><tr><th>نیرو</th><th>کارکرد</th><th>مساعده</th><th>پرداخت</th><th>مانده</th></tr></thead><tbody>'+bal+'</tbody></table></div></div><div class="box"><div class="bh">ریز</div><div class="tw"><table class="d"><thead><tr><th>نوع</th><th>تاریخ</th><th>نیرو</th><th>مبلغ</th></tr></thead><tbody>'+body+'</tbody></table></div></div>';
}
function pageE(){
var body="";
DB.exp.forEach(function(x){body+='<tr><td>هزینه</td><td>'+esc(x.date)+'</td><td>'+esc(x.title)+'</td><td>'+mon(x.amt)+'</td></tr>'});
DB.inc.forEach(function(x){body+='<tr><td>درآمد</td><td>'+esc(x.date)+'</td><td>'+esc(x.title)+'</td><td>'+mon(x.amt)+'</td></tr>'});
if(!body)body=empty(4);
return '<div class="box"><div class="bh">ثبت</div><div class="bb"><form id="fe" class="fg"><div><label>نوع</label><select name="k"><option value="e">هزینه</option><option value="i">درآمد</option></select></div><div><label>عنوان</label><input name="title" required/></div><div><label>تاریخ</label><input name="date" required/></div><div><label>مبلغ</label><input name="amt" required inputmode="numeric"/></div><div style="display:flex;align-items:flex-end"><button class="btn bg" type="submit">ثبت</button></div></form><p id="ee" class="err hid"></p></div></div><div class="box"><div class="bh">فهرست</div><div class="tw"><table class="d"><thead><tr><th>نوع</th><th>تاریخ</th><th>عنوان</th><th>مبلغ</th></tr></thead><tbody>'+body+'</tbody></table></div></div>';
}
function pageC(){
var acc=DB.acc.map(function(a){return '<tr><td>'+esc(a.name)+'</td><td>'+mon(a.bal)+'</td></tr>'}).join("");
var tx=DB.tx.length?DB.tx.slice().reverse().map(function(t){return '<tr><td>'+esc(t.date)+'</td><td>'+(t.ty==="in"?"دریافت":"پرداخت")+'</td><td>'+mon(t.amt)+'</td></tr>'}).join(""):empty(3);
var opts=DB.acc.map(function(a){return '<option value="'+a.id+'">'+esc(a.name)+'</option>'}).join("");
return '<div class="box"><div class="bh">موجودی</div><div class="tw"><table class="d"><thead><tr><th>حساب</th><th>موجودی</th></tr></thead><tbody>'+acc+'</tbody></table></div></div><div class="box"><div class="bh">تراکنش</div><div class="bb"><form id="fc" class="fg"><div><label>حساب</label><select name="aid">'+opts+'</select></div><div><label>نوع</label><select name="ty"><option value="in">دریافت</option><option value="out">پرداخت</option></select></div><div><label>تاریخ</label><input name="date" required/></div><div><label>مبلغ</label><input name="amt" required inputmode="numeric"/></div><div style="display:flex;align-items:flex-end"><button class="btn bg" type="submit">ثبت</button></div></form><p id="ec" class="err hid"></p></div></div><div class="box"><div class="bh">گردش</div><div class="tw"><table class="d"><thead><tr><th>تاریخ</th><th>نوع</th><th>مبلغ</th></tr></thead><tbody>'+tx+'</tbody></table></div></div>';
}
function pageCh(){
var rows=DB.checks.length?DB.checks.map(function(c){return '<tr><td>'+(c.ty==="r"?"دریافتی":"پرداختی")+'</td><td>'+esc(c.no)+'</td><td>'+mon(c.amt)+'</td><td>'+esc(c.due)+'</td></tr>'}).join(""):empty(4);
return '<div class="box"><div class="bh">ثبت چک</div><div class="bb"><form id="fch" class="fg"><div><label>نوع</label><select name="ty"><option value="r">دریافتی</option><option value="p">پرداختی</option></select></div><div><label>شماره</label><input name="no" required/></div><div><label>مبلغ</label><input name="amt" required inputmode="numeric"/></div><div><label>سررسید</label><input name="due" required/></div><div style="display:flex;align-items:flex-end"><button class="btn bg" type="submit">ثبت</button></div></form><p id="ech" class="err hid"></p></div></div><div class="box"><div class="bh">فهرست</div><div class="tw"><table class="d"><thead><tr><th>نوع</th><th>شماره</th><th>مبلغ</th><th>سررسید</th></tr></thead><tbody>'+rows+'</tbody></table></div></div>';
}
function pageV(){
var rows=DB.vendors.length?DB.vendors.map(function(v){return '<tr><td>'+esc(v.code)+'</td><td>'+esc(v.name)+'</td><td>'+esc(v.phone||'-')+'</td></tr>'}).join(""):empty(3);
return '<div class="box"><div class="bh">ثبت فروشنده</div><div class="bb"><form id="fv" class="fg"><div><label>کد</label><input name="code" required/></div><div><label>نام</label><input name="name" required/></div><div><label>تلفن</label><input name="phone"/></div><div style="display:flex;align-items:flex-end"><button class="btn bg" type="submit">ذخیره</button></div></form></div></div><div class="box"><div class="bh">فهرست</div><div class="tw"><table class="d"><thead><tr><th>کد</th><th>نام</th><th>تلفن</th></tr></thead><tbody>'+rows+'</tbody></table></div></div>';
}
function pagePu(){
var vo=DB.vendors.map(function(v){return '<option value="'+v.id+'">'+esc(v.name)+'</option>'}).join("");
var rows=DB.buys.length?DB.buys.map(function(b){var v=DB.vendors.find(function(z){return z.id===b.vid});return '<tr><td>'+esc(b.date)+'</td><td>'+(v?esc(v.name):'-')+'</td><td>'+esc(b.mat)+'</td><td>'+mon(b.total)+'</td></tr>'}).join(""):empty(4);
return '<div class="box"><div class="bh">ثبت خرید</div><div class="bb"><form id="fpu" class="fg"><div><label>فروشنده</label><select name="vid" required><option value="">...</option>'+vo+'</select></div><div><label>تاریخ</label><input name="date" required/></div><div><label>مصالح</label><input name="mat" required/></div><div><label>مقدار</label><input name="qty" type="number" step="0.01" value="1" required/></div><div><label>قیمت واحد</label><input name="up" required inputmode="numeric"/></div><div><label>پرداخت‌شده</label><input name="paid" value="0" inputmode="numeric"/></div><div style="display:flex;align-items:flex-end"><button class="btn bg" type="submit">ثبت</button></div></form><p id="epu" class="err hid"></p></div></div><div class="box"><div class="bh">فهرست</div><div class="tw"><table class="d"><thead><tr><th>تاریخ</th><th>فروشنده</th><th>مصالح</th><th>جمع</th></tr></thead><tbody>'+rows+'</tbody></table></div></div>';
}
function pageR(){
var cash=DB.acc.reduce(function(s,a){return s+a.bal},0);
var work=DB.logs.reduce(function(s,l){return s+l.amt},0);
return '<div class="box"><div class="bh">خلاصه</div><div class="bb"><div class="row"><div class="stat"><div class="l">موجودی</div><div class="v">'+mon(cash)+'</div></div><div class="stat"><div class="l">کارکرد</div><div class="v">'+mon(work)+'</div></div><div class="stat"><div class="l">هزینه</div><div class="v">'+mon(DB.exp.reduce(function(s,e){return s+e.amt},0))+'</div></div><div class="stat"><div class="l">درآمد</div><div class="v">'+mon(DB.inc.reduce(function(s,e){return s+e.amt},0))+'</div></div></div></div></div>';
}
function pageS(){
return '<div class="box"><div class="bh">پشتیبان</div><div class="bb"><button type="button" class="btn bp" id="ex">دانلود JSON</button> <label class="btn bo" style="cursor:pointer">بازیابی<input type="file" id="im" accept=".json" style="display:none"/></label> <button type="button" class="btn bd" id="rs">پاک‌سازی</button><p class="hint">داده فقط در همین مرورگر ذخیره می‌شود.</p></div></div>';
}
var P={d:{t:"داشبورد",f:pageD},p:{t:"پروژه‌ها",f:pageP},w:{t:"نیروها",f:pageW},l:{t:"کارکرد",f:pageL},pay:{t:"پرداخت",f:pagePay},e:{t:"هزینه/درآمد",f:pageE},c:{t:"صندوق",f:pageC},ch:{t:"چک",f:pageCh},pu:{t:"خرید",f:pagePu},v:{t:"فروشنده",f:pageV},r:{t:"گزارش",f:pageR},s:{t:"پشتیبان",f:pageS}};
function go(id){
document.getElementById("side").classList.remove("open");
[].forEach.call(document.querySelectorAll("#nav button"),function(b){b.className=b.getAttribute("data-id")===id?"on":""});
var x=P[id]||P.d;document.getElementById("pt").textContent=x.t;document.getElementById("ct").innerHTML=x.f();bind();
}
function bind(){
[].forEach.call(document.querySelectorAll("[data-g]"),function(b){b.onclick=function(){go(b.getAttribute("data-g"))}});
var fp=document.getElementById("fp");
if(fp)fp.onsubmit=function(e){e.preventDefault();var fd=new FormData(fp),er=document.getElementById("ep");try{var c=String(fd.get("code")).trim();if(DB.projects.some(function(p){return p.code===c}))throw new Error("کد تکراری");DB.projects.push({id:uid(),code:c,name:String(fd.get("name")).trim(),city:String(fd.get("city")||"").trim(),amt:num(fd.get("amt"))});save();toast("ذخیره شد");go("p")}catch(x){er.textContent=x.message;er.className="err"}};
[].forEach.call(document.querySelectorAll("[data-dp]"),function(b){b.onclick=function(){if(confirm("حذف؟")){DB.projects=DB.projects.filter(function(p){return p.id!==b.getAttribute("data-dp")});save();go("p")}}});
var fw=document.getElementById("fw");
if(fw)fw.onsubmit=function(e){e.preventDefault();var fd=new FormData(fw),er=document.getElementById("ew");try{var c=String(fd.get("code")).trim();if(DB.workers.some(function(w){return w.code===c}))throw new Error("کد تکراری");DB.workers.push({id:uid(),code:c,fn:String(fd.get("fn")).trim(),ln:String(fd.get("ln")).trim(),wage:num(fd.get("wage"))});save();toast("ذخیره شد");go("w")}catch(x){er.textContent=x.message;er.className="err"}};
[].forEach.call(document.querySelectorAll("[data-dw]"),function(b){b.onclick=function(){if(confirm("حذف؟")){DB.workers=DB.workers.filter(function(w){return w.id!==b.getAttribute("data-dw")});save();go("w")}}});
var fl=document.getElementById("fl");
if(fl)fl.onsubmit=function(e){e.preventDefault();var fd=new FormData(fl),er=document.getElementById("el");try{var q=+fd.get("qty"),r=num(fd.get("rate"));DB.logs.push({id:uid(),pid:String(fd.get("pid")),wid:String(fd.get("wid")),date:String(fd.get("date")).trim(),qty:q,rate:r,amt:Math.round(q*r)});save();toast("ثبت شد");go("l")}catch(x){er.textContent=x.message;er.className="err"}};
[].forEach.call(document.querySelectorAll("[data-dl]"),function(b){b.onclick=function(){DB.logs=DB.logs.filter(function(l){return l.id!==b.getAttribute("data-dl")});save();go("l")}});
var fpay=document.getElementById("fpay");
if(fpay)fpay.onsubmit=function(e){e.preventDefault();var fd=new FormData(fpay),er=document.getElementById("epay");try{var it={id:uid(),wid:String(fd.get("wid")),date:String(fd.get("date")).trim(),amt:num(fd.get("amt"))};if(fd.get("k")==="a")DB.adv.push(it);else DB.pays.push(it);save();toast("ثبت شد");go("pay")}catch(x){er.textContent=x.message;er.className="err"}};
var fe=document.getElementById("fe");
if(fe)fe.onsubmit=function(e){e.preventDefault();var fd=new FormData(fe),er=document.getElementById("ee");try{var it={id:uid(),title:String(fd.get("title")).trim(),date:String(fd.get("date")).trim(),amt:num(fd.get("amt"))};if(fd.get("k")==="e")DB.exp.push(it);else DB.inc.push(it);save();toast("ثبت شد");go("e")}catch(x){er.textContent=x.message;er.className="err"}};
var fc=document.getElementById("fc");
if(fc)fc.onsubmit=function(e){e.preventDefault();var fd=new FormData(fc),er=document.getElementById("ec");try{var a=num(fd.get("amt")),id=String(fd.get("aid")),ty=String(fd.get("ty")),acc=DB.acc.find(function(x){return x.id===id});if(ty==="in")acc.bal+=a;else{if(acc.bal<a)throw new Error("موجودی کافی نیست");acc.bal-=a}DB.tx.push({id:uid(),aid:id,ty:ty,amt:a,date:String(fd.get("date")).trim()});save();toast("ثبت شد");go("c")}catch(x){er.textContent=x.message;er.className="err"}};
var fch=document.getElementById("fch");
if(fch)fch.onsubmit=function(e){e.preventDefault();var fd=new FormData(fch),er=document.getElementById("ech");try{DB.checks.push({id:uid(),ty:String(fd.get("ty")),no:String(fd.get("no")).trim(),amt:num(fd.get("amt")),due:String(fd.get("due")).trim()});save();toast("ثبت شد");go("ch")}catch(x){er.textContent=x.message;er.className="err"}};
var fv=document.getElementById("fv");
if(fv)fv.onsubmit=function(e){e.preventDefault();var fd=new FormData(fv),c=String(fd.get("code")).trim();if(DB.vendors.some(function(v){return v.code===c})){toast("کد تکراری");return}DB.vendors.push({id:uid(),code:c,name:String(fd.get("name")).trim(),phone:String(fd.get("phone")||"").trim()});save();toast("ذخیره شد");go("v")};
var fpu=document.getElementById("fpu");
if(fpu)fpu.onsubmit=function(e){e.preventDefault();var fd=new FormData(fpu),er=document.getElementById("epu");try{var q=+fd.get("qty"),up=num(fd.get("up")),paid=num(fd.get("paid")||0);DB.buys.push({id:uid(),vid:String(fd.get("vid")),date:String(fd.get("date")).trim(),mat:String(fd.get("mat")).trim(),qty:q,up:up,total:Math.round(q*up),paid:paid});save();toast("ثبت شد");go("pu")}catch(x){er.textContent=x.message;er.className="err"}};
var ex=document.getElementById("ex");
if(ex)ex.onclick=function(){var a=document.createElement("a");a.href=URL.createObjectURL(new Blob([JSON.stringify(DB,null,2)],{type:"application/json"}));a.download="pupak401.json";a.click();toast("دانلود شد")};
var im=document.getElementById("im");
if(im)im.onchange=function(){var f=im.files[0];if(!f)return;var r=new FileReader();r.onload=function(){try{DB=Object.assign(def(),JSON.parse(r.result));save();toast("بازیابی شد");go("s")}catch(e){toast("فایل نامعتبر")}};r.readAsText(f)};
var rs=document.getElementById("rs");
if(rs)rs.onclick=function(){if(confirm("پاک شود؟")){DB=def();save();toast("پاک شد");go("s")}};
}
function nav(){document.getElementById("nav").innerHTML=M.map(function(m){return '<li><button type="button" data-id="'+m.id+'">'+m.t+'</button></li>'}).join("");[].forEach.call(document.querySelectorAll("#nav button"),function(b){b.onclick=function(){go(b.getAttribute("data-id"))}})}
function app(){document.getElementById("login").style.display="none";document.getElementById("shell").className="shell on";nav();go("d")}
document.getElementById("lf").onsubmit=function(e){e.preventDefault();var u=document.getElementById("u").value.trim(),p=document.getElementById("p").value,er=document.getElementById("le");if(u==="admin"&&p==="admin123"){sessionStorage.setItem(S,"1");er.className="err hid";app()}else{er.textContent="اشتباه است";er.className="err"}};
document.getElementById("out").onclick=function(){document.getElementById("shell").className="shell";document.getElementById("login").style.display="grid";sessionStorage.removeItem(S)};
document.getElementById("mt").onclick=function(){document.getElementById("side").classList.toggle("open")};
if(sessionStorage.getItem(S)==="1")app();
})();
</script>
</body>
</html>
