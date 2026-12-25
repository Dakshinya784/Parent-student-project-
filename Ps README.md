<!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<meta name="claude:viewport-fit-sides" content="cover">
<title>ParentTeacher Connect</title>
<meta name="claude:search" content="A demo parent-teacher portal with parent, teacher and admin logins. Users register, message each other, check grades and attendance, pay sample fees, book meetings and view reports. Pink and white school communication website.">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@600;700&family=Nunito+Sans:opsz,wght@6..12,400;6..12,700&display=swap">
<style>
/* Layout: sticky top navigation, one view at a time, cards in a responsive grid */
:root{
  --pink:#EC4899; --pink-deep:#BE185D; --blush:#FCE7F3;
  --bg:#FFF8FC; --card:#FFFFFF; --ink:#3B1D2E; --muted:#7A5A6C; --line:#F5CFE2;
  --ok:#15803D; --warn:#A16207; --bad:#B91C1C; --btn-ink:#FFFFFF;
  --head:'Baloo 2','Trebuchet MS',sans-serif; --body:'Nunito Sans','Segoe UI',sans-serif;
}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){
  --blush:#4A1D36; --bg:#1C0F17; --card:#2A1722; --ink:#FCE7F3; --muted:#D3A9C0; --line:#532A42;
  --pink-deep:#F9A8D4; --btn-ink:#3B0A23; --ok:#4ADE80; --warn:#FACC15; --bad:#FCA5A5; color-scheme:dark}}
:root[data-theme="dark"]{
  --blush:#4A1D36; --bg:#1C0F17; --card:#2A1722; --ink:#FCE7F3; --muted:#D3A9C0; --line:#532A42;
  --pink-deep:#F9A8D4; --btn-ink:#3B0A23; --ok:#4ADE80; --warn:#FACC15; --bad:#FCA5A5; color-scheme:dark}

*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 var(--body)}
h1,h2,h3{font-family:var(--head);line-height:1.2;margin:0 0 .5rem}
h1{font-size:1.9rem} h2{font-size:1.25rem}
.wrap{max-width:1100px;margin:0 auto;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}

/* Navigation */
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:20;background:var(--card);border-bottom:3px solid var(--pink)}
.bar{display:flex;align-items:center;gap:.6rem;flex-wrap:wrap;padding-block:.6rem}
.brand{font:700 1.25rem var(--head);color:var(--pink-deep);margin-right:auto}
nav{display:flex;flex-wrap:wrap;gap:.25rem;width:100%}
nav a{padding:.3rem .7rem;border-radius:99px;color:var(--ink);text-decoration:none;font-weight:700;font-size:.9rem}
nav a:hover{background:var(--blush)}
nav a.on{background:var(--pink-deep);color:var(--btn-ink)}
#menuBtn{display:none}

/* Components */
main{padding-block:1.5rem 3rem}
.grid{display:grid;gap:1rem;grid-template-columns:repeat(auto-fit,minmax(min(100%,300px),1fr));margin-bottom:1rem}
.card{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:1.1rem;min-width:0;margin-bottom:1rem;animation:rise .35s ease}
.grid>.card{margin:0}
@keyframes rise{from{transform:translateY(8px)}to{transform:none}}
.stats{display:grid;gap:.75rem;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));margin-bottom:1rem}
.stat{background:var(--blush);border-radius:16px;padding:.9rem 1rem}
.stat b{display:block;font:700 1.7rem var(--head);color:var(--pink-deep)}
button,.btn{font:700 .9rem var(--body);border:2px solid var(--pink-deep);background:var(--pink-deep);color:var(--btn-ink);border-radius:99px;padding:.4rem 1rem;cursor:pointer;text-decoration:none;display:inline-block}
button:hover,.btn:hover{filter:brightness(1.1)}
.ghost{background:transparent;color:var(--pink-deep)}
.small{padding:.15rem .65rem;font-size:.8rem}
:focus-visible{outline:3px solid var(--pink);outline-offset:2px}
form{display:grid;gap:.7rem;grid-template-columns:repeat(auto-fit,minmax(min(100%,200px),1fr));align-items:end}
label{display:grid;gap:.2rem;font-weight:700;font-size:.85rem}
input,select,textarea{font:inherit;width:100%;min-width:0;padding:.45rem .65rem;border:1px solid var(--line);border-radius:10px;background:var(--card);color:var(--ink)}
.full{grid-column:1/-1}
.scroll{overflow-x:auto}
table{width:100%;border-collapse:collapse;font-size:.9rem;font-variant-numeric:tabular-nums}
th,td{text-align:left;padding:.5rem .6rem;border-bottom:1px solid var(--line);vertical-align:top}
th{color:var(--muted);font-size:.78rem;text-transform:uppercase;letter-spacing:.05em}
.tag{display:inline-block;border:1px solid currentColor;border-radius:99px;padding:0 .55rem;font-size:.75rem;font-weight:700;white-space:nowrap}
.ok{color:var(--ok)} .warn{color:var(--warn)} .bad{color:var(--bad)}
.muted{color:var(--muted)}
.row{display:flex;flex-wrap:wrap;gap:.5rem;align-items:center;margin-bottom:.75rem}
.row>select,.row>input{width:auto;flex:1 1 180px;max-width:320px}
.item{border-bottom:1px solid var(--line);padding:.6rem 0;overflow-wrap:anywhere}
.meter{height:8px;border-radius:9px;background:var(--blush);overflow:hidden}
.meter i{display:block;height:100%;background:var(--pink)}
.cal{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:3px;text-align:center;font-size:.8rem}
.cal div{border:1px solid var(--line);border-radius:8px;min-height:38px;padding:2px}
.cal .has{background:var(--pink-deep);color:var(--btn-ink);font-weight:700}
.gallery{display:grid;gap:.6rem;grid-template-columns:repeat(auto-fit,minmax(130px,1fr))}
.photo{aspect-ratio:4/3;border-radius:12px;display:grid;place-content:center;text-align:center;font-size:2.2rem;background:var(--blush)}
.photo span{font:700 .85rem var(--body)}
.auth{max-width:560px;margin:0 auto}
#toast{position:fixed;left:50%;transform:translateX(-50%);bottom:calc(16px + env(safe-area-inset-bottom,0px));background:var(--ink);color:var(--bg);padding:.6rem 1.1rem;border-radius:12px;font-weight:700;max-width:90%;z-index:30}

/* Responsive: hamburger menu on small screens */
@media (max-width:760px){
  #menuBtn{display:inline-block}
  nav{display:none;flex-direction:column}
  nav.open{display:flex}
  h1{font-size:1.5rem}
}
@media print{header,form,button,.btn,#toast{display:none!important} body{background:#fff}}
@media (prefers-reduced-motion:reduce){.card{animation:none}}
</style>
<header>
  <div class="wrap bar">
    <div class="brand">👨‍👩‍👧‍👦 ParentTeacher Connect</div>
    <span id="who" class="muted"></span>
    <button id="themeBtn" class="ghost small" type="button">🌓 Theme</button>
    <button id="logoutBtn" class="ghost small" type="button" data-act="logout" hidden>Log out</button>
    <button id="menuBtn" class="small" type="button" aria-label="Open menu">☰ Menu</button>
    <nav id="nav"></nav>
  </div>
</header>
<main class="wrap" id="app"></main>
<div id="toast" role="status" hidden></div>

<script>
/* ========== 1. HELPERS ========== */
const $ = s => document.querySelector(s);
const esc = v => String(v ?? '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const iso = d => `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`;
const day = n => { const d = new Date(); d.setDate(d.getDate()+n); return iso(d); };
const nextId = list => list.reduce((m, x) => Math.max(m, x.id), 0) + 1;
const money = n => '₹' + Number(n).toLocaleString('en-IN');
const gradeOf = m => m >= 90 ? 'A+' : m >= 80 ? 'A' : m >= 70 ? 'B' : m >= 60 ? 'C' : m >= 40 ? 'D' : 'F';
const framed = window.self !== window.top; // previews in a frame block downloads and printing

/* ========== 2. SAMPLE DATA (fictional) ========== */
function seed() {
  const data = {
    parents: [
      {id:1, name:'Mrs. Priya Sharma', email:'priya@example.com', password:'demo123', phone:'+91 90000 00001', address:'Mumbai', notify:true},
      {id:2, name:'Mr. Raj Patel', email:'raj@example.com', password:'demo123', phone:'+91 90000 00002', address:'Delhi', notify:true}
    ],
    teachers: [
      {id:1, name:'Mr. Suresh Kumar', email:'suresh@example.com', password:'demo123', phone:'+91 90000 00003', subject:'Mathematics', class_assigned:'5-A', availability:'Mon-Fri 9AM-3PM'},
      {id:2, name:'Ms. Anita Rao', email:'anita@example.com', password:'demo123', phone:'+91 90000 00004', subject:'English', class_assigned:'3-B', availability:'Mon-Thu 10AM-2PM'}
    ],
    admins: [{id:1, name:'School Admin', email:'admin@example.com', password:'admin123'}],
    students: [
      {id:1, name:'Rahul Sharma', class:'5', section:'A', parent_id:1, teacher_id:1},
      {id:2, name:'Riya Sharma', class:'3', section:'B', parent_id:1, teacher_id:2},
      {id:3, name:'Amit Patel', class:'5', section:'A', parent_id:2, teacher_id:1}
    ],
    messages: [
      {id:1, from:'t1', to:'p1', subject:'Rahul is doing well', body:'He solved every problem in class today.', time:day(-2)+' 10:30', read:false},
      {id:2, from:'p2', to:'t1', subject:'Regarding academic progress', body:"Could we discuss Amit's performance?", time:day(-1)+' 18:05', read:false}
    ],
    academic: [], attendance: [],
    behavior: [
      {id:1, student_id:1, date:day(-3), note:'Helped a classmate with fractions.', type:'Positive'},
      {id:2, student_id:3, date:day(-5), note:'Forgot the homework notebook.', type:'Needs attention'}
    ],
    homework: [
      {id:1, student_id:1, title:'Fractions worksheet', due:day(2), done:false},
      {id:2, student_id:2, title:'Read chapter 4', due:day(1), done:false},
      {id:3, student_id:3, title:'Fractions worksheet', due:day(2), done:true}
    ],
    fees: [
      {id:1, student_id:1, fee_type:'Tuition (Term 3)', amount:12000, due:day(10), paid_date:''},
      {id:2, student_id:1, fee_type:'Transport', amount:3000, due:day(-20), paid_date:day(-25)},
      {id:3, student_id:2, fee_type:'Tuition (Term 3)', amount:10000, due:day(-2), paid_date:''},
      {id:4, student_id:3, fee_type:'Tuition (Term 3)', amount:12000, due:day(10), paid_date:day(-1)}
    ],
    meetings: [{id:1, parent_id:1, teacher_id:1, date:day(4), time:'11:00', agenda:'Term progress review', status:'Scheduled'}],
    events: [
      {id:1, title:'Parent-Teacher Meet', date:day(9), details:'Classrooms open 10 AM to 1 PM.'},
      {id:2, title:'Annual Sports Day', date:day(20), details:'Students report by 8 AM in sports uniform.'}
    ],
    emails: []
  };
  // marks for three subjects and ten school days of attendance per student
  let a = 1, t = 1;
  data.students.forEach((s, i) => {
    ['Mathematics','English','Science'].forEach((subject, j) =>
      data.academic.push({id:a++, student_id:s.id, subject, test:'Unit Test 2', marks:72 + ((i*11 + j*7) % 25), comments:'Good effort'}));
    for (let n = -1, count = 0; count < 10; n--) {
      const date = day(n);
      if (new Date(date+'T12:00').getDay() % 6 === 0) continue; // skip weekends
      data.attendance.push({id:t++, student_id:s.id, date, status: (count + i) % 7 === 3 ? 'Absent' : 'Present'});
      count++;
    }
  });
  return data;
}

/* ========== 3. STATE (saved in localStorage when available) ========== */
const store = {
  get(k) { try { return JSON.parse(localStorage.getItem(k)); } catch { return null; } },
  set(k, v) { try { localStorage.setItem(k, JSON.stringify(v)); } catch {} }
};
let db = store.get('ptc-data') || seed();
let user = store.get('ptc-user');          // {role, id}
let pick = { student:null, date:day(0), box:'inbox', reply:null, edit:null, month:0, csv:'' };
const save = () => { store.set('ptc-data', db); store.set('ptc-user', user); };

/* ========== 4. ROLE-BASED ACCESS ========== */
const listFor = role => db[role + 's'];
const me = () => user && listFor(user.role).find(x => x.id === user.id);
const key = () => user.role[0] + user.id;  // p1, t2, a1
const person = k => db[{p:'parents', t:'teachers', a:'admins'}[k[0]]].find(x => x.id === +k.slice(1));
const nameOf = k => person(k)?.name || 'Removed user';
const staff = () => user.role !== 'parent';
const myStudents = () => db.students.filter(s => user.role === 'admin' || (user.role === 'parent' ? s.parent_id === user.id : s.teacher_id === user.id));
const mine = list => { const ids = myStudents().map(s => s.id); return list.filter(x => ids.includes(x.student_id)); };
const student = id => db.students.find(s => s.id === id);
const current = () => { const l = myStudents(); return l.find(s => s.id === pick.student) || l[0]; };
const myMeetings = () => db.meetings.filter(m => user.role === 'admin' || m[user.role+'_id'] === user.id);
function contacts() {
  const all = [...db.parents.map(x => 'p'+x.id), ...db.teachers.map(x => 't'+x.id), 'a1'];
  if (user.role === 'admin') return all.filter(k => k !== key());
  const ids = user.role === 'parent' ? myStudents().map(s => 't'+s.teacher_id) : myStudents().map(s => 'p'+s.parent_id);
  return [...new Set([...ids, 'a1'])].filter(person);
}

const PAGES = { dashboard:'Dashboard', parents:'Parents', teachers:'Teachers', students:'Students', messages:'Messages', academic:'Academic',
  attendance:'Attendance', fees:'Fees', events:'Events', meetings:'Meetings', reports:'Reports' };
const allowed = () => Object.keys(PAGES).filter(p =>
  user.role === 'admin' || (user.role === 'parent' ? !['parents','teachers'].includes(p) : !['parents','teachers','fees'].includes(p)));

/* ========== 5. SMALL UI BUILDERS ========== */
const card = (title, body) => `<section class="card"><h2>${title}</h2>${body}</section>`;
const table = (heads, rows) => rows.length
  ? `<div class="scroll"><table><thead><tr>${heads.map(h => `<th>${h}</th>`).join('')}</tr></thead><tbody>${rows.map(r => `<tr>${r.map(c => `<td>${c}</td>`).join('')}</tr>`).join('')}</tbody></table></div>`
  : '<p class="muted">Nothing here yet.</p>';
const tag = (text, tone) => `<span class="tag ${tone}">${esc(text)}</span>`;
const btn = (act, id, label, cls='small ghost') => `<button type="button" class="${cls}" data-act="${act}" data-id="${id}">${label}</button>`;
const del = (list, id) => `<button type="button" class="small ghost" data-act="delete" data-list="${list}" data-id="${id}">Delete</button>`;
const field = (label, name, type='text', value='', extra='required') =>
  `<label>${label}<input id="f-${name}" name="${name}" type="${type}" value="${esc(value)}" ${extra}></label>`;
const options = (pairs, chosen) => pairs.map(([v, t]) => `<option value="${esc(v)}" ${String(v) === String(chosen) ? 'selected' : ''}>${esc(t)}</option>`).join('');
const select = (label, name, pairs, chosen) => `<label>${label}<select id="f-${name}" name="${name}" required>${options(pairs, chosen)}</select></label>`;
const form = (name, fields, submit) => `<form data-form="${name}">${fields}<div><button type="submit">${submit}</button></div></form>`;
const studentPicker = () => { const s = current(); return `<div class="row"><select id="studentPick" aria-label="Choose student">${options(myStudents().map(x => [x.id, `${x.name} (${x.class}-${x.section})`]), s?.id)}</select></div>`; };
const studentSelect = () => select('Student', 'student_id', myStudents().map(s => [s.id, s.name]), current()?.id);
const searchBox = () => `<div class="row"><input id="search" type="search" placeholder="Search this page" aria-label="Search"></div>`;
const rate = id => { const r = db.attendance.filter(a => a.student_id === id); return r.length ? Math.round(100 * r.filter(a => a.status === 'Present').length / r.length) : 0; };
const average = id => { const r = db.academic.filter(a => a.student_id === id); return r.length ? Math.round(r.reduce((s, a) => s + a.marks, 0) / r.length) : 0; };
const feeStatus = f => f.paid_date ? tag('Paid', 'ok') : f.due < day(0) ? tag('Overdue', 'bad') : tag('Due', 'warn');

/* ========== 6. PAGES ========== */
const views = {
  dashboard() {
    const inbox = db.messages.filter(m => m.to === key());
    const unread = inbox.filter(m => !m.read).length;
    const meets = myMeetings().filter(m => m.date >= day(0) && m.status !== 'Cancelled').sort((a, b) => (a.date+a.time).localeCompare(b.date+b.time));
    const due = mine(db.fees).filter(f => !f.paid_date);
    const events = db.events.filter(e => e.date >= day(0)).sort((a, b) => a.date.localeCompare(b.date));
    const stats = [['Unread messages', unread], ['Upcoming meetings', meets.length], [user.role === 'parent' ? 'My children' : 'Students', myStudents().length],
      user.role === 'teacher' ? ['Homework set', mine(db.homework).length] : ['Fees pending', money(due.reduce((s, f) => s + f.amount, 0))]];
    if (user.role === 'admin') stats.push(['Parents', db.parents.length], ['Teachers', db.teachers.length]);
    const notes = [
      ...(unread ? [`✉️ ${unread} unread message(s)`] : []),
      ...due.map(f => `💳 ${esc(student(f.student_id).name)}: ${esc(f.fee_type)} due ${f.due}`),
      ...meets.slice(0, 2).map(m => `📅 Meeting on ${m.date} at ${m.time} (${esc(m.status)})`),
      ...events.slice(0, 2).map(e => `🎉 ${esc(e.title)} on ${e.date}`)];
    return `<div class="stats">${stats.map(([l, v]) => `<div class="stat"><b>${v}</b>${l}</div>`).join('')}</div>
    <div class="grid">
      ${card('Notifications', notes.map(n => `<div class="item">${n}</div>`).join('') || '<p class="muted">All caught up.</p>')}
      ${card('Recent messages', inbox.slice(-3).reverse().map(m => `<div class="item"><b>${esc(m.subject)}</b><br><span class="muted">${esc(nameOf(m.from))} · ${m.time}</span></div>`).join('') || '<p class="muted">No messages yet.</p>')}
      ${card('Student snapshot', myStudents().map(s => `<div class="item"><b>${esc(s.name)}</b> · average ${average(s.id)}% · attendance ${rate(s.id)}%<div class="meter"><i style="width:${rate(s.id)}%"></i></div></div>`).join('') || '<p class="muted">No students assigned.</p>')}
      ${user.role === 'admin' ? card('System monitoring', `<p>${db.messages.length} messages, ${db.attendance.length} attendance records, ${db.meetings.length} meetings.</p>${db.emails.slice(-5).reverse().map(e => `<div class="item">📧 ${esc(e)}</div>`).join('') || '<p class="muted">No simulated emails yet.</p>'}${btn('reset', 0, 'Reset demo data')}`) : ''}
    </div>`;
  },

  parents() {
    const p = db.parents.find(x => x.id === pick.edit) || {};
    const fields = field('Full name','name','text',p.name) + field('Email','email','email',p.email) + field('Phone','phone','tel',p.phone) +
      field('Address','address','text',p.address) + (p.id ? '' : field('Password','password','password','','required minlength="6"') +
      field('Child name','child') + select('Class','class',[1,2,3,4,5,6,7,8,9,10].map(n => [n,n])) + select('Section','section',[['A','A'],['B','B'],['C','C']])) +
      select('Email notifications','notify',[['yes','Yes'],['no','No']], p.notify === false ? 'no' : 'yes');
    return card(p.id ? 'Edit parent' : 'Register a parent', form('parent', fields, p.id ? 'Save changes' : 'Register parent')) +
      card('All parents', searchBox() + table(['Name','Contact','Children','Actions'], db.parents.map(x => [esc(x.name), `${esc(x.email)}<br>${esc(x.phone)}`,
        esc(db.students.filter(s => s.parent_id === x.id).map(s => s.name).join(', ')), btn('edit', x.id, 'Edit') + ' ' + del('parents', x.id)])));
  },

  teachers() {
    const t = db.teachers.find(x => x.id === pick.edit) || {};
    return card(t.id ? 'Edit teacher' : 'Register a teacher', form('teacher', teacherFields(t), t.id ? 'Save changes' : 'Register teacher')) +
      card('All teachers', searchBox() + table(['Name','Subject','Class','Availability','Contact','Actions'], db.teachers.map(x =>
        [esc(x.name), esc(x.subject), esc(x.class_assigned), esc(x.availability), `${esc(x.email)}<br>${esc(x.phone)}`, btn('edit', x.id, 'Edit') + ' ' + del('teachers', x.id)])));
  },

  students() {
    const s = current();
    if (!s) return card('Student profile', '<p>No students are assigned to you yet.</p>');
    const notes
