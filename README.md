<!doctype html>
<html lang="en">
<head>
  
<style>
body {
    background: linear-gradient(135deg, #f8f5ff, #e9d5ff, #ddd6fe);
    font-family: 'Segoe UI', sans-serif;
    color: #1e1b4b;
    min-height: 100vh;
}

h1, h2, h3 {
    color: #4c1d95;
}

button {
    background: linear-gradient(135deg, #7c3aed, #9333ea);
    color: white;
    border: none;
    border-radius: 12px;
    padding: 12px 22px;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    transform: translateY(-3px);
    box-shadow: 0 8px 20px #a78bfa;
}

.card {
    background: white;
    border-radius: 18px;
    box-shadow: 0 8px 25px #ddd6fe;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-5px);
}
</style>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Tech AI Academy</title>
<style>
:root{--navy:#14213d;--blue:#2563eb;--bg:#f4f7fb;--line:#dce3ee}*{box-sizing:border-box}body{margin:0;font-family:Arial,sans-serif;background:var(--bg);color:#172033}header{background:var(--navy);color:white;padding:18px 5%;display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}header h1{font-size:22px;margin:0}main{max-width:1100px;margin:24px auto;padding:0 14px}.card{background:white;border:1px solid var(--line);border-radius:14px;padding:18px;margin:14px 0;box-shadow:0 4px 16px #14213d0b}.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:14px}input,textarea,select,button{font:inherit;padding:11px;border:1px solid #cbd5e1;border-radius:9px;width:100%;margin:6px 0}textarea{min-height:85px}button{background:var(--blue);color:white;border:0;font-weight:700;cursor:pointer}button.secondary{background:#e8eef9;color:var(--navy)}button.danger{background:#b42318}.hidden{display:none!important}.muted{color:#64748b;font-size:14px}.tabs{display:flex;gap:8px;flex-wrap:wrap}.tabs button{width:auto}.item{border:1px solid var(--line);padding:12px;border-radius:10px;margin:9px 0}.item h3{margin:0 0 6px}.status{padding:10px;border-radius:9px;background:#eef5ff;margin:10px 0}.row{display:flex;gap:8px;align-items:center;flex-wrap:wrap}.row button{width:auto}.small{font-size:13px}a{color:#1d4ed8}label{font-size:14px;font-weight:700}footer{text-align:center;color:#64748b;padding:24px}
</style>
</head>
<body>
<header><h1>🎓 Tech AI Academy</h1><div id="headerUser">Computer Learning Portal</div></header>
<main>
<section id="authView" class="card">
<h2>Welcome to Tech AI Academy</h2><p class="muted">Sign in or create a student account. Teacher accounts must be approved by the academy administrator.</p>
<div class="grid">
<div><h3>Login</h3><label>Email</label><input id="loginEmail" type="email" autocomplete="username"><label>Password</label><input id="loginPassword" type="password" autocomplete="current-password"><button id="loginBtn">Login</button></div>
<div><h3>Student Registration</h3><label>Full name</label><input id="regName" autocomplete="name"><label>Email</label><input id="regEmail" type="email" autocomplete="email"><label>Password (at least 6 characters)</label><input id="regPassword" type="password" autocomplete="new-password"><button id="registerBtn">Create Student Account</button></div>
</div><div id="authMsg" class="status" aria-live="polite">Please log in to continue.</div>
</section>
<section id="appView" class="hidden">
<div class="card row"><div style="flex:1"><strong id="welcome"></strong><div id="roleText" class="muted"></div></div><button id="logoutBtn" class="secondary">Logout</button></div>
<div id="studentPanel" class="hidden">
<div class="tabs"><button data-tab="studentCourses">Courses</button><button data-tab="studentAttendance">Daily Attendance</button><button data-tab="studentAssignments">Assignments</button><button data-tab="studentQuizzes">Quizzes</button><button data-tab="studentResults">My Results</button></div>
<section id="studentCourses" class="card"><h2>Available Courses</h2><div id="courseList"></div></section>
<section id="studentAttendance" class="card hidden"><h2>Daily Attendance</h2><p>Mark your attendance for today.</p><button id="markAttendance">Mark Today's Attendance</button><div id="attendanceMsg" class="status"></div><div id="attendanceList"></div></section>
<section id="studentAssignments" class="card hidden"><h2>Assignments</h2><div id="assignmentList"></div></section>
<section id="studentQuizzes" class="card hidden"><h2>Quizzes</h2><div id="quizList"></div></section>
<section id="studentResults" class="card hidden"><h2>My Results</h2><div id="resultList"></div></section>
</div>
<div id="teacherPanel" class="hidden">
<div class="status"><strong>Teacher Admin Panel</strong><br><span class="small">Manage courses and learning activities. Add PDF/video links hosted on services your school is authorized to use.</span></div>
<div class="tabs"><button data-tab="manageCourses">Course Management</button><button data-tab="manageAssignments">Assignments</button><button data-tab="manageQuizzes">Quizzes</button><button data-tab="teacherAttendance">Student Attendance</button><button data-tab="teacherSubmissions">Submissions & Results</button></div>
<section id="manageCourses" class="card"><h2>Add / Manage Courses</h2><input id="courseTitle" placeholder="Course title"><textarea id="courseDescription" placeholder="Course description"></textarea><input id="courseVideo" placeholder="Video lesson URL (optional)"><input id="coursePdf" placeholder="PDF notes URL (optional)"><button id="saveCourse">Add Course</button><div id="teacherCourseList"></div></section>
<section id="manageAssignments" class="card hidden"><h2>Create Assignment</h2><input id="assignmentTitle" placeholder="Assignment title"><textarea id="assignmentDescription" placeholder="Instructions"></textarea><input id="assignmentCourse" placeholder="Course name"><input id="assignmentDue" type="date"><button id="saveAssignment">Publish Assignment</button><div id="teacherAssignmentList"></div></section>
<section id="manageQuizzes" class="card hidden"><h2>Create Quiz</h2><input id="quizTitle" placeholder="Quiz title"><input id="quizCourse" placeholder="Course name"><input id="quizQuestion" placeholder="Question"><input id="option0" placeholder="Option A"><input id="option1" placeholder="Option B"><input id="option2" placeholder="Option C"><input id="option3" placeholder="Option D"><select id="correctOption"><option value="0">Correct answer: A</option><option value="1">Correct answer: B</option><option value="2">Correct answer: C</option><option value="3">Correct answer: D</option></select><button id="saveQuiz">Publish Quiz</button><div id="teacherQuizList"></div></section>
<section id="teacherAttendance" class="card hidden"><h2>Attendance Overview</h2><button id="loadAttendance">Refresh Attendance</button><div id="teacherAttendanceList"></div></section>
<section id="teacherSubmissions" class="card hidden"><h2>Assignment Submissions & Quiz Results</h2><button id="loadSubmissions">Refresh Submissions</button><div id="teacherSubmissionsList"></div></section>
</div>
</section>
</main><footer>Tech AI Academy · Learn step by step</footer>
<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.14.1/firebase-app.js";
import { getAuth, createUserWithEmailAndPassword, signInWithEmailAndPassword, signOut, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/10.14.1/firebase-auth.js";
import { getFirestore, collection, doc, getDoc, getDocs, setDoc, addDoc, updateDoc, deleteDoc, query, where, serverTimestamp } from "https://www.gstatic.com/firebasejs/10.14.1/firebase-firestore.js";

// Existing Tech AI Academy Firebase project configuration
const firebaseConfig = {
  apiKey: "AIzaSyAYbdbCQknbXvvtrkpfE-5V8Aw4aXX82Wo",
  authDomain: "tech-ai-academy.firebaseapp.com",
  projectId: "tech-ai-academy",
  storageBucket: "tech-ai-academy.firebasestorage.app",
  messagingSenderId: "548562509163",
  appId: "1:548562509163:web:a7483d5dd27a8a59ddc02e"
};
const app = initializeApp(firebaseConfig), auth = getAuth(app), db = getFirestore(app);
const $ = id => document.getElementById(id);
let currentUser=null, currentRole="student", currentName="";
const msg=(id,s)=>$(id).textContent=s;
const esc=s=>String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const karachiDate=()=>new Intl.DateTimeFormat("en-CA",{timeZone:"Asia/Karachi",year:"numeric",month:"2-digit",day:"2-digit"}).format(new Date());
const safeUrl=u=>{try{const x=new URL(u);return ["https:","http:"].includes(x.protocol)?x.href:null}catch{return null}};
function showApp(user,role,name){$("authView").classList.add("hidden");$("appView").classList.remove("hidden");$("welcome").textContent=`Welcome, ${name||user.email}`;$("headerUser").textContent=user.email;$("roleText").textContent=role==="teacher"?"Teacher account":"Student account";$("studentPanel").classList.toggle("hidden",role!=="student");$("teacherPanel").classList.toggle("hidden",role!=="teacher");}
function showAuth(message){$("appView").classList.add("hidden");$("authView").classList.remove("hidden");if(message)msg("authMsg",message);}
async function getRole(user){const t=await getDoc(doc(db,"teachers",user.uid));if(t.exists()&&t.data().active===true)return {role:"teacher",name:t.data().name||"Teacher"};const u=await getDoc(doc(db,"users",user.uid));return {role:"student",name:u.exists()?u.data().name:"Student"};}
$("registerBtn").onclick=async()=>{try{const name=$("regName").value.trim(),email=$("regEmail").value.trim(),password=$("regPassword").value;if(!name||!email||password.length<6)throw Error("Name, valid email and password of at least 6 characters are required.");const c=await createUserWithEmailAndPassword(auth,email,password);await setDoc(doc(db,"users",c.user.uid),{name,email,createdAt:serverTimestamp()});msg("authMsg","Student account created. You are signing in…");}catch(e){msg("authMsg",e.message)}};
$("loginBtn").onclick=async()=>{try{await signInWithEmailAndPassword(auth,$("loginEmail").value.trim(),$("loginPassword").value)}catch(e){msg("authMsg",e.message)}};
$("logoutBtn").onclick=()=>signOut(auth);
onAuthStateChanged(auth,async user=>{if(!user){currentUser=null;showAuth();return}try{currentUser=user;const r=await getRole(user);currentRole=r.role;currentName=r.name;showApp(user,r.role,r.name);if(r.role==="teacher")await loadTeacherLists();else await loadStudent();}catch(e){showAuth("Could not load account: "+e.message)}});
document.querySelectorAll("[data-tab]").forEach(b=>b.onclick=()=>{const panel=b.closest("#studentPanel,#teacherPanel");panel.querySelectorAll("section").forEach(s=>s.classList.add("hidden"));$(b.dataset.tab).classList.remove("hidden")});
async function rows(name){const snap=await getDocs(collection(db,name));return snap.docs.map(d=>({id:d.id,...d.data()}))}
function linkLine(label,url){const u=safeUrl(url);return u?`<p><a href="${esc(u)}" target="_blank" rel="noopener noreferrer">${label}</a></p>`:""}
async function loadStudent(){await Promise.all([loadCourses(),loadAttendance(),loadAssignments(),loadQuizzes(),loadResults()])}
async function loadCourses(){const list=await rows("courses");$("courseList").innerHTML=list.length?list.map(c=>`<div class="item"><h3>${esc(c.title)}</h3><p>${esc(c.description)}</p>${linkLine("Open video lesson",c.video)}${linkLine("Open PDF notes",c.pdf)}</div>`).join(""):"No courses published yet."}
async function loadAttendance(){const snap=await getDocs(query(collection(db,"attendance"),where("uid","==",currentUser.uid)));const mine=snap.docs.map(d=>({id:d.id,...d.data()})).sort((x,y)=>(y.date||"").localeCompare(x.date||""));$("attendanceMsg").textContent=mine.some(x=>x.date===karachiDate())?"Attendance already marked for today.":"You have not marked attendance today."; $("attendanceList").innerHTML=mine.map(x=>`<div class="item">${esc(x.date)} — Present</div>`).join("")}
$("markAttendance").onclick=async()=>{try{const date=karachiDate(),id=currentUser.uid+"_"+date,ref=doc(db,"attendance",id),existing=await getDoc(ref);if(!existing.exists())await setDoc(ref,{uid:currentUser.uid,email:currentUser.email,date,status:"Present",createdAt:serverTimestamp()});await loadAttendance()}catch(e){msg("attendanceMsg",e.message)}};
async function loadAssignments(){const a=await rows("assignments");$("assignmentList").innerHTML=a.length?a.map(x=>`<div class="item"><h3>${esc(x.title)}</h3><p>${esc(x.description)}</p><p class="muted">${esc(x.course||"")} · Due: ${esc(x.due||"Not set")}</p><textarea id="answer_${esc(x.id)}" placeholder="Write your answer or paste a link to your work"></textarea><button data-submit="${esc(x.id)}">Submit</button></div>`).join(""):"No assignments yet.";document.querySelectorAll("[data-submit]").forEach(b=>b.onclick=async()=>{try{const id=b.dataset.submit,answer=$("answer_"+id).value.trim();if(!answer)throw Error("Please enter your answer.");await addDoc(collection(db,"submissions"),{assignmentId:id,uid:currentUser.uid,email:currentUser.email,answer,createdAt:serverTimestamp()});b.textContent="Submitted";b.disabled=true}catch(e){alert(e.message)}})}
async function loadQuizzes(){const qz=await rows("quizzes");$("quizList").innerHTML=qz.length?qz.map(q=>`<div class="item"><h3>${esc(q.title)}</h3><p>${esc(q.course||"")}</p><p>${esc(q.question)}</p>${(q.options||[]).map((o,i)=>`<label><input style="width:auto" type="radio" name="q_${esc(q.id)}" value="${i}"> ${esc(o)}</label><br>`).join("")}<button data-quiz="${esc(q.id)}">Submit Quiz</button></div>`).join(""):"No quizzes available.";document.querySelectorAll("[data-quiz]").forEach(b=>b.onclick=async()=>{try{const id=b.dataset.quiz,q=qz.find(x=>x.id===id),chosen=document.querySelector(`input[name="q_${CSS.escape(id)}"]:checked`);if(!chosen)throw Error("Choose an answer first.");const score=Number(chosen.value)===Number(q.correct)?1:0;await addDoc(collection(db,"results"),{quizId:id,title:q.title,uid:currentUser.uid,email:currentUser.email,score,total:1,createdAt:serverTimestamp()});b.textContent=`Submitted — ${score}/1`;b.disabled=true}catch(e){alert(e.message)}})}
async function loadResults(){const snap=await getDocs(query(collection(db,"results"),where("uid","==",currentUser.uid)));const mine=snap.docs.map(d=>({id:d.id,...d.data()}));$("resultList").innerHTML=mine.map(x=>`<div class="item">${esc(x.title)} — ${esc(x.score)}/${esc(x.total)}</div>`).join("")||"No quiz results yet."}
async function loadTeacherLists(){const [c,a,qz]=await Promise.all([rows("courses"),rows("assignments"),rows("quizzes")]);$("teacherCourseList").innerHTML=c.map(x=>`<div class="item"><strong>${esc(x.title)}</strong><button class="danger" data-del-course="${esc(x.id)}">Delete</button></div>`).join("")||"No courses.";document.querySelectorAll("[data-del-course]").forEach(b=>b.onclick=async()=>{if(confirm("Delete this course?")){await deleteDoc(doc(db,"courses",b.dataset.delCourse));await loadTeacherLists()}});$("teacherAssignmentList").innerHTML=a.map(x=>`<div class="item">${esc(x.title)} <button class="danger" data-del-assignment="${esc(x.id)}">Delete</button></div>`).join("")||"No assignments.";document.querySelectorAll("[data-del-assignment]").forEach(b=>b.onclick=async()=>{if(confirm("Delete this assignment?")){await deleteDoc(doc(db,"assignments",b.dataset.delAssignment));await loadTeacherLists()}});$("teacherQuizList").innerHTML=qz.map(x=>`<div class="item">${esc(x.title)} <button class="danger" data-del-quiz="${esc(x.id)}">Delete</button></div>`).join("")||"No quizzes.";document.querySelectorAll("[data-del-quiz]").forEach(b=>b.onclick=async()=>{if(confirm("Delete this quiz?")){await deleteDoc(doc(db,"quizzes",b.dataset.delQuiz));await loadTeacherLists()}})}
$("saveCourse").onclick=async()=>{try{const title=$("courseTitle").value.trim();if(!title)throw Error("Enter a course title.");await addDoc(collection(db,"courses"),{title,description:$("courseDescription").value.trim(),video:$("courseVideo").value.trim(),pdf:$("coursePdf").value.trim(),createdAt:serverTimestamp(),createdBy:currentUser.uid});["courseTitle","courseDescription","courseVideo","coursePdf"].forEach(id=>$(id).value="");await loadTeacherLists()}catch(e){alert(e.message)}};
$("saveAssignment").onclick=async()=>{try{const title=$("assignmentTitle").value.trim();if(!title)throw Error("Enter an assignment title.");await addDoc(collection(db,"assignments"),{title,description:$("assignmentDescription").value.trim(),course:$("assignmentCourse").value.trim(),due:$("assignmentDue").value,createdAt:serverTimestamp()});await loadTeacherLists();alert("Assignment published.")}catch(e){alert(e.message)}};
$("saveQuiz").onclick=async()=>{try{const title=$("quizTitle").value.trim(),question=$("quizQuestion").value.trim(),options=[0,1,2,3].map(i=>$("option"+i).value.trim());if(!title||!question||options.some(x=>!x))throw Error("Complete the title, question and all four options.");await addDoc(collection(db,"quizzes"),{title,course:$("quizCourse").value.trim(),question,options,correct:Number($("correctOption").value),createdAt:serverTimestamp()});await loadTeacherLists();alert("Quiz published.")}catch(e){alert(e.message)}};
$("loadAttendance").onclick=async()=>{try{const a=await rows("attendance");$("teacherAttendanceList").innerHTML=a.map(x=>`<div class="item">${esc(x.email)} — ${esc(x.date)} — ${esc(x.status)}</div>`).join("")||"No attendance yet."}catch(e){alert(e.message)}};
$("loadSubmissions").onclick=async()=>{try{const [s,r]=await Promise.all([rows("submissions"),rows("results")]);$("teacherSubmissionsList").innerHTML="<h3>Assignments</h3>"+(s.map(x=>`<div class="item">${esc(x.email)}<p>${esc(x.answer)}</p></div>`).join("")||"No submissions.")+"<h3>Quiz Results</h3>"+(r.map(x=>`<div class="item">${esc(x.email)} — ${esc(x.title)}: ${esc(x.score)}/${esc(x.total)}</div>`).join("")||"No results.")}catch(e){alert(e.message)}};
</script>
</body></html>
