'use client';

import { useMemo, useState } from 'react';

const facilityTemplates = {
  commercial: {
    label: 'Commercial Office / Retail',
    sites: ['Reception', 'Offices', 'Boardrooms', 'Customer Areas', 'Staff Facilities'],
    areas: ['Reception', 'Offices', 'Boardroom', 'Public Washrooms', 'Staff Kitchen', 'Store Room'],
    sections: [
      { id: 'public', name: 'Public & Customer Areas', weight: 20, questions: ['Reception, counters, and public surfaces are clean', 'Floors are clean, dry, and free from visible dirt', 'Customer bins are available and not overflowing'] },
      { id: 'washrooms', name: 'Washrooms', weight: 25, questions: ['Toilets, basins, taps, mirrors, and floors are clean', 'Soap, toilet paper, and hand-drying supplies are stocked', 'Bins and sanitary units are clean and not overflowing'] },
      { id: 'touchpoints', name: 'High-touch Points', weight: 20, questions: ['Door handles, counters, switches, and shared equipment are clean', 'Handrails, access points, and customer-facing touchpoints are clean'] },
      { id: 'chemical', name: 'Cleaning Store', weight: 10, questions: ['Chemicals are labelled and stored correctly', 'Cleaning tools are clean and stored hygienically'] }
    ]
  },
  education: {
    label: 'Education / Campus',
    sites: ['Main Campus', 'Library', 'Student Housing', 'Administration', 'Sports Facility'],
    areas: ['Public Washrooms', 'Classrooms', 'Library', 'Kitchens / Tea Areas', 'Common Areas', 'Cleaning Store'],
    sections: [
      { id: 'washrooms', name: 'Washrooms & Hand Hygiene', weight: 25, questions: ['Toilets, urinals, basins, taps, and mirrors are clean and sanitised', 'Soap, toilet paper, and hand-drying facilities are available', 'Floors are clean, dry, and free from odours'] },
      { id: 'learning', name: 'Learning & Shared Spaces', weight: 15, questions: ['Desks, counters, and frequently used surfaces are clean', 'Waste bins are available and not overflowing', 'Floors are swept, mopped, or vacuumed to standard'] },
      { id: 'food', name: 'Food / Tea Areas', weight: 15, questions: ['Food-contact and preparation surfaces are clean and sanitised', 'Sinks, taps, counters, and appliances are visibly clean', 'No visible pest activity or food residue buildup'] },
      { id: 'chemical', name: 'Cleaning Store & Chemical Control', weight: 15, questions: ['Chemicals are correctly labelled and safely stored', 'Dilution bottles are labelled and in good condition'] }
    ]
  },
  healthcare: {
    label: 'Healthcare / Clinic',
    sites: ['Reception', 'Consulting Rooms', 'Treatment Rooms', 'Waiting Area', 'Ablutions'],
    areas: ['Reception', 'Waiting Area', 'Treatment Room', 'Consulting Room', 'Washrooms', 'Waste Holding Area'],
    sections: [
      { id: 'clinical', name: 'Clinical Surface Hygiene', weight: 25, questions: ['Patient-contact surfaces are cleaned and disinfected between use', 'Treatment beds, chairs, and counters are visibly clean', 'No blood, bodily fluid, or contamination risk is visible'] },
      { id: 'hand', name: 'Hand Hygiene Facilities', weight: 20, questions: ['Hand soap or sanitiser is available at required points', 'Hand-drying facilities are available and stocked', 'Basins, taps, dispensers, and splashbacks are clean'] },
      { id: 'waste', name: 'Healthcare Waste Handling', weight: 20, questions: ['Waste containers are available, clean, and not overflowing', 'Sharps or clinical waste containers are safely stored where applicable'] }
    ]
  },
  food: {
    label: 'Food Service / Canteen',
    sites: ['Kitchen', 'Serving Area', 'Dining Area', 'Dry Store', 'Scullery'],
    areas: ['Kitchen', 'Food Prep Area', 'Scullery', 'Serving Counter', 'Dining Area', 'Dry Store'],
    sections: [
      { id: 'surfaces', name: 'Food-contact Surfaces', weight: 25, questions: ['Food preparation surfaces are clean and sanitised', 'Cutting boards, utensils, and equipment are clean and stored correctly', 'No visible food residue, grease buildup, or cross-contamination risk'] },
      { id: 'equipment', name: 'Kitchen Equipment Hygiene', weight: 20, questions: ['Cooking equipment, fridges, and counters are clean externally', 'Sinks, taps, splashbacks, and drains are clean'] },
      { id: 'waste', name: 'Waste & Pest Prevention', weight: 20, questions: ['Bins are lined, closed where required, and not overflowing', 'No visible pest activity, droppings, or food waste buildup'] }
    ]
  },
  industrial: {
    label: 'Industrial / Factory / Warehouse',
    sites: ['Production Floor', 'Warehouse', 'Offices', 'Staff Ablutions', 'Dispatch Area'],
    areas: ['Production Area', 'Warehouse', 'Staff Ablutions', 'Change Room', 'Loading Bay', 'Chemical Store'],
    sections: [
      { id: 'floor', name: 'Floor Hygiene & Safety', weight: 20, questions: ['Floors are clean, dry, and free from slip hazards', 'Spills, dust, residues, and debris are controlled', 'Walkways and emergency routes are clear'] },
      { id: 'staff', name: 'Staff Facilities', weight: 20, questions: ['Ablutions are clean, stocked, and odour-free', 'Change rooms and lockers are clean and orderly where applicable'] },
      { id: 'chemical', name: 'Chemical Control', weight: 15, questions: ['Chemicals are labelled, stored, and controlled safely', 'No unlabelled or leaking chemical containers are present'] }
    ]
  }
};

const initialActions = [
  { id: 1, title: 'Refill empty soap dispenser in public washroom', site: 'Public Washrooms', severity: 'Critical', status: 'Open', due: 'Today', owner: 'Team Leader' },
  { id: 2, title: 'Resolve odour issue in staff ablution area', site: 'Staff Facilities', severity: 'Major', status: 'In progress', due: 'Tomorrow', owner: 'Operations Manager' },
  { id: 3, title: 'Relabel chemical dilution bottle in cleaning store', site: 'Cleaning Store', severity: 'Minor', status: 'Verified', due: 'Closed', owner: 'Supervisor' }
];

const nav = ['Dashboard', 'Facility Setup', 'Run Audit', 'Areas & Questions', 'Corrective Actions', 'Reports', 'Phase 1 Status'];

function makeAnswers(sections) {
  const answers = {};
  sections.forEach((section) => section.questions.forEach((q, i) => { answers[`${section.id}-${i}`] = i === 0 ? 2 : 3; }));
  return answers;
}

function score(sections, answers) {
  let total = 0;
  let weight = 0;
  sections.forEach((section) => {
    let sectionTotal = 0;
    let sectionMax = 0;
    section.questions.forEach((q, i) => {
      const value = answers[`${section.id}-${i}`];
      if (value !== 'na') { sectionTotal += Number(value || 0); sectionMax += 3; }
    });
    if (sectionMax > 0) { total += (sectionTotal / sectionMax) * section.weight; weight += section.weight; }
  });
  return weight === 0 ? 0 : Math.round((total / weight) * 100);
}

function rating(s) {
  if (s >= 90) return 'Excellent';
  if (s >= 80) return 'Acceptable';
  if (s >= 70) return 'Needs improvement';
  if (s >= 60) return 'Poor';
  return 'Critical';
}

export default function Page() {
  const [user, setUser] = useState(null);
  const [authMode, setAuthMode] = useState('login');
  const [active, setActive] = useState('Dashboard');
  const [org, setOrg] = useState('Demo Organisation');
  const [facility, setFacility] = useState('commercial');
  const [customAreas, setCustomAreas] = useState(['Executive Boardroom']);
  const [customSections, setCustomSections] = useState([{ id: 'custom_boardroom', name: 'Custom: Executive Boardroom', weight: 5, questions: ['Boardroom table, chairs, screens, and shared equipment are clean before meetings'] }]);
  const template = facilityTemplates[facility];
  const sections = useMemo(() => [...template.sections, ...customSections], [template, customSections]);
  const areas = useMemo(() => [...template.areas, ...customAreas], [template, customAreas]);
  const [site, setSite] = useState('Reception');
  const [area, setArea] = useState('Public Washrooms');
  const [auditor, setAuditor] = useState('Team Leader');
  const [answers, setAnswers] = useState(() => makeAnswers(sections));
  const [notes, setNotes] = useState({});
  const [actions, setActions] = useState(initialActions);
  const [newArea, setNewArea] = useState('');
  const [newSection, setNewSection] = useState('');
  const [newQuestion, setNewQuestion] = useState('');
  const [showReport, setShowReport] = useState(false);
  const auditScore = score(sections, answers);

  const findings = sections.flatMap((section) => section.questions.map((q, i) => ({ key: `${section.id}-${i}`, section: section.name, question: q, value: answers[`${section.id}-${i}`], note: notes[`${section.id}-${i}`] }))).filter((f) => f.value !== 'na' && Number(f.value) < 3);

  function login(e) { e.preventDefault(); setUser({ name: 'CleanAudit Admin', email: 'admin@cleanaudit.co.za', role: 'Platform Owner' }); }
  function setFacilityType(value) { setFacility(value); setSite(facilityTemplates[value].sites[0]); setArea(facilityTemplates[value].areas[0]); setAnswers(makeAnswers([...facilityTemplates[value].sections, ...customSections])); }
  function addArea() { const v = newArea.trim(); if (!v) return; setCustomAreas([...customAreas, v]); setArea(v); setNewArea(''); }
  function addQuestion() { const q = newQuestion.trim(); if (!q) return; const name = newSection.trim() || 'Custom Requirements'; const id = `custom_${name.toLowerCase().replace(/[^a-z0-9]+/g, '_')}`; const exists = customSections.find((s) => s.id === id); if (exists) setCustomSections(customSections.map((s) => s.id === id ? { ...s, questions: [...s.questions, q] } : s)); else setCustomSections([...customSections, { id, name: `Custom: ${name}`, weight: 5, questions: [q] }]); setAnswers({ ...answers, [`${id}-0`]: 3 }); setNewQuestion(''); }
  function createAction(f) { const severity = Number(f.value) === 0 ? 'Critical' : Number(f.value) === 1 ? 'Major' : 'Minor'; setActions([{ id: Date.now(), title: f.question, site: area, severity, status: 'Open', due: severity === 'Critical' ? 'Today' : '3 days', owner: 'Unassigned' }, ...actions]); }

  if (!user) return (
    <main className="authShell">
      <section>
        <div className="brandPill"><span className="logoBox">🛡️</span><div><b>CleanAudit</b><br/><small>Powered by EC Clean</small></div></div>
        <h1 className="heroTitle">Digital hygiene audits for professional facilities.</h1>
        <p className="heroCopy">Clients sign up, select their facility type, receive the correct audit requirements, add their own areas or questions, and start tracking corrective actions.</p>
        <div className="featureGrid"><div className="feature">✓ Facility templates</div><div className="feature">✓ Photo findings</div><div className="feature">✓ Corrective actions</div></div>
      </section>
      <section className="card"><div className="cardInner">
        <p className="topline">Phase 1 foundation</p><h2>{authMode === 'login' ? 'Sign in' : 'Create account'}</h2><p className="muted">Demo admin login. Real Supabase Auth connects in Phase 2.</p>
        <form onSubmit={login}>
          <label className="label">Email<input className="input" defaultValue="admin@cleanaudit.co.za" /></label>
          <label className="label">Password<input className="input" type="password" defaultValue="password123" /></label>
          <button className="btn full">Enter CleanAudit</button>
        </form>
        <p className="muted">Demo only: no real account is created yet.</p>
        <button className="linkBtn" onClick={() => setAuthMode(authMode === 'login' ? 'signup' : 'login')}>{authMode === 'login' ? 'Need an account? Sign up' : 'Already have an account? Sign in'}</button>
      </div></section>
    </main>
  );

  return (
    <div className="page">
      <header className="appHeader"><div className="headerInner"><div className="brand"><span className="logoBox">🛡️</span><div><b>CleanAudit</b><br/><small className="muted">Facility-specific hygiene audits</small></div></div><div><b>{user.name}</b> <span className="badge">{user.role}</span> <button className="btn secondary" onClick={() => setUser(null)}>Sign out</button></div></div></header>
      <main className="appMain">
        <aside className="sidebar card"><div className="cardInner">{nav.map((n) => <button key={n} className={`navBtn ${active === n ? 'active' : ''}`} onClick={() => setActive(n)}>{n}</button>)}</div></aside>
        <section className="stack">
          {active === 'Dashboard' && <><div><p className="topline">{org} • {template.label}</p><h1 className="h1">Hygiene performance dashboard</h1><p className="muted">The audit template changes automatically according to the client’s facility type.</p></div><div className="card"><div className="cardInner"><b>Phase 1 app foundation</b><p className="muted">Login shell, protected dashboard, onboarding setup, and facility-template engine are now in place.</p><span className="badge">Onboarding ready</span></div></div><div className="statGrid"><Stat label="Current Audit Score" value={`${auditScore}%`} sub={rating(auditScore)} /><Stat label="Open Actions" value={actions.filter(a=>a.status !== 'Verified').length} sub="Needs follow-up" /><Stat label="Template Questions" value={sections.reduce((s,x)=>s+x.questions.length,0)} sub={template.label} /><Stat label="Custom Areas" value={customAreas.length} sub="Client-added areas" /></div><SectionPerformance sections={sections} answers={answers} /></>}

          {active === 'Facility Setup' && <><div><p className="topline">Client onboarding</p><h1 className="h1">Facility setup</h1><p className="muted">When a client signs up, CleanAudit loads the right audit requirements based on their facility type.</p></div><div className="card"><div className="cardInner formGrid"><label className="label">Organisation / client name<input className="input" value={org} onChange={(e)=>setOrg(e.target.value)} /></label><label className="label">Facility type<select className="select" value={facility} onChange={(e)=>setFacilityType(e.target.value)}>{Object.entries(facilityTemplates).map(([k,v])=><option key={k} value={k}>{v.label}</option>)}</select></label></div></div><div className="grid2"><div className="card"><div className="cardInner"><h3>Loaded audit sections</h3>{sections.map(s=><div className="section" key={s.id}><b>{s.name}</b><p className="muted">{s.questions.length} questions</p></div>)}</div></div><div className="card"><div className="cardInner"><h3>Available areas</h3><div className="areaGrid">{areas.map(a=><div className="area" key={a}>📍 {a}</div>)}</div></div></div></div></>}

          {active === 'Run Audit' && <><div><p className="topline">New audit • {template.label}</p><h1 className="h1">Facility hygiene audit</h1><p className="muted">Mobile scoring with comments and corrective actions.</p></div><div className="card"><div className="cardInner formGrid"><label className="label">Site<select className="select" value={site} onChange={(e)=>setSite(e.target.value)}>{template.sites.map(s=><option key={s}>{s}</option>)}</select></label><label className="label">Area<select className="select" value={area} onChange={(e)=>setArea(e.target.value)}>{areas.map(a=><option key={a}>{a}</option>)}</select></label><label className="label">Auditor<input className="input" value={auditor} onChange={(e)=>setAuditor(e.target.value)} /></label><div><p className="muted">Live score</p><div className="statValue">{auditScore}%</div></div></div></div>{sections.map(section=><div className="card" key={section.id}><div className="cardInner"><h3>{section.name}</h3><p className="muted">Weighting: {section.weight}%</p>{section.questions.map((q,i)=>{const key=`${section.id}-${i}`; return <div className="question" key={key}><b>{q}</b><p className="muted">3 = compliant, 2 = minor, 1 = major, 0 = critical</p><div className="scoreRow">{[3,2,1,0,'na'].map(v=><button key={v} className={`scoreBtn ${answers[key] === v ? 'active' : ''}`} onClick={()=>setAnswers({...answers,[key]:v})}>{v==='na'?'N/A':v}</button>)}</div>{answers[key] !== 3 && answers[key] !== 'na' && <div className="scoreRow"><input className="input" placeholder="Add finding note" value={notes[key]||''} onChange={(e)=>setNotes({...notes,[key]:e.target.value})}/><button className="btn" onClick={()=>createAction({question:q,value:answers[key]})}>Create action</button></div>}</div>})}</div></div>)}<button className="btn" onClick={()=>setShowReport(true)}>Generate report</button></>}

          {active === 'Areas & Questions' && <><div><p className="topline">Client profile customisation</p><h1 className="h1">Areas & questions</h1><p className="muted">Clients can add their own areas and audit questions when the default template does not cover something.</p></div><div className="grid2"><div className="card"><div className="cardInner"><h3>Add custom area</h3><input className="input" placeholder="Area name" value={newArea} onChange={(e)=>setNewArea(e.target.value)} /><br/><br/><button className="btn" onClick={addArea}>Add area</button></div></div><div className="card"><div className="cardInner"><h3>Add custom audit question</h3><input className="input" placeholder="Section name" value={newSection} onChange={(e)=>setNewSection(e.target.value)} /><textarea className="textarea" placeholder="Question" value={newQuestion} onChange={(e)=>setNewQuestion(e.target.value)} /><button className="btn" onClick={addQuestion}>Add question</button></div></div></div></>}

          {active === 'Corrective Actions' && <><div><p className="topline">Action management</p><h1 className="h1">Corrective actions</h1><p className="muted">Assign, close, and verify hygiene findings.</p></div>{actions.map(a=><div className="card" key={a.id}><div className="cardInner action"><div><span className={`badge ${a.severity==='Critical'?'red':a.severity==='Major'?'warn':''}`}>{a.severity}</span> <span className="badge">{a.status}</span><h3>{a.title}</h3><p className="muted">{a.site} • Owner: {a.owner} • Due: {a.due}</p></div><button className="btn" onClick={()=>setActions(actions.map(x=>x.id===a.id?{...x,status:'Verified'}:x))}>Verify</button></div></div>)}</>}

          {active === 'Reports' && <><div><p className="topline">Reporting</p><h1 className="h1">Audit reports</h1><p className="muted">Client-ready report summaries. PDF export connects in Phase 2.</p></div><div className="card"><div className="cardInner"><h3>{org} Hygiene Audit</h3><p className="muted">{template.label} • {site} • {area} • Score {auditScore}% • {findings.length} findings</p><button className="btn" onClick={()=>setShowReport(true)}>Preview report</button></div></div></>}

          {active === 'Phase 1 Status' && <><div><p className="topline">Build progress</p><h1 className="h1">Phase 1 foundation status</h1><p className="muted">Ready for Supabase Auth, PostgreSQL storage, photo uploads, and Vercel production deployment.</p></div><div className="grid2"><div className="card"><div className="cardInner"><h3>Completed</h3>{['CleanAudit app shell','Demo admin login','Protected dashboard','Facility type onboarding','Template loading engine','Custom area and question builder','Audit scoring engine','Corrective action mock','Report preview mock'].map(x=><p key={x}>✓ {x}</p>)}</div></div><div className="card"><div className="cardInner"><h3>Next backend connections</h3>{['Supabase Auth','PostgreSQL tables','Save audits and answers','Photo storage','PDF reports','Custom domain'].map(x=><p key={x}>→ {x}</p>)}</div></div></div></>}
        </section>
      </main>
      {showReport && <div style={{position:'fixed',inset:0,background:'rgba(2,6,23,.7)',padding:24,overflow:'auto'}} onClick={()=>setShowReport(false)}><div className="card" style={{maxWidth:800,margin:'40px auto'}} onClick={(e)=>e.stopPropagation()}><div className="cardInner"><button className="btn secondary" style={{float:'right'}} onClick={()=>setShowReport(false)}>Close</button><div className="reportHero"><p>CleanAudit</p><h2>{org}</h2><p>{template.label} • {site} • {area}</p><div className="reportStats"><div className="reportStat"><small>Score</small><h2>{auditScore}%</h2></div><div className="reportStat"><small>Findings</small><h2>{findings.length}</h2></div><div className="reportStat"><small>Rating</small><h2>{rating(auditScore)}</h2></div></div></div><h3>Findings</h3>{findings.length===0?<p>No findings recorded.</p>:findings.map(f=><div className="section" key={f.key}><b>{f.question}</b><p className="muted">{f.section} • Score {f.value}/3</p><p>{f.note || 'No note added.'}</p></div>)}</div></div></div>}
    </div>
  );
}

function Stat({ label, value, sub }) { return <div className="card"><div className="cardInner"><p className="muted">{label}</p><div className="statValue">{value}</div><small className="muted">{sub}</small></div></div>; }
function SectionPerformance({ sections, answers }) { return <div className="card"><div className="cardInner"><h3>Facility audit requirements</h3>{sections.map((section)=>{const s=score([section],answers); return <div key={section.id} style={{margin:'16px 0'}}><b>{section.name}</b><span style={{float:'right'}}>{s}%</span><div style={{height:12,background:'#e2e8f0',borderRadius:99,overflow:'hidden',marginTop:8}}><div style={{height:'100%',width:`${s}%`,background:'#059669'}} /></div></div>})}</div></div>; }
