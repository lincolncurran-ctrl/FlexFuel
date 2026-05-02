# FlexFuel
Workout Trainer is an all-in-one fitness app with a customizable workout timer, AI coach, and progress tracking. Create and edit exercises, follow guided sessions, save workout history, and get rest-day reminders. Designed to make workouts simple, flexible, and motivating.
import { useState, useEffect, useRef, useCallback } from "react";

// ─── Themes ────────────────────────────────────────────────────────────────
const THEMES = {
  dark: {
    name:"Dark", bg:"#08090f", surface:"#111318", surfaceAlt:"#1a1c25",
    border:"rgba(255,255,255,0.08)", text:"#ffffff", textSub:"rgba(255,255,255,0.4)",
    textMuted:"rgba(255,255,255,0.15)", accent1:"#FF4D4D", accent2:"#FFB830", accent3:"#3DD9B3",
    gridLine:"rgba(255,255,255,0.012)", shadow:"rgba(0,0,0,0.6)", isDark:true,
  },
  light: {
    name:"Light", bg:"#f0f2f7", surface:"#ffffff", surfaceAlt:"#e8eaf0",
    border:"rgba(0,0,0,0.08)", text:"#0d0f1a", textSub:"rgba(0,0,0,0.45)",
    textMuted:"rgba(0,0,0,0.18)", accent1:"#e63946", accent2:"#f4a261", accent3:"#2a9d8f",
    gridLine:"rgba(0,0,0,0.04)", shadow:"rgba(0,0,0,0.15)", isDark:false,
  },
};

const DEFAULT_BLOCKS = [
  { id:1, name:"Push Ups",  detail:"10 reps",     duration:30, emoji:"💪" },
  { id:2, name:"Sit Ups",   detail:"10 reps",     duration:30, emoji:"🔥" },
  { id:3, name:"Rest",      detail:"Breathe easy",duration:15, emoji:"😮‍💨" },
];
const EMOJIS = ["💪","🔥","😮‍💨","🏃","🧘","⚡","🦵","🤸","🏋️","👊","🎯","🥊","🧗","🚴","🏊"];
let nextId = 4;

function hexToRgb(hex="#000000") {
  try {
    return `${parseInt(hex.slice(1,3),16)},${parseInt(hex.slice(3,5),16)},${parseInt(hex.slice(5,7),16)}`;
  } catch { return "0,0,0"; }
}

// ─── Sound Engine ──────────────────────────────────────────────────────────
function useSound(enabled) {
  const ctx = useRef(null);
  const getCtx = () => {
    if (!ctx.current) ctx.current = new (window.AudioContext||window.webkitAudioContext)();
    return ctx.current;
  };
  const beep = useCallback((freq=440, dur=0.12, type="sine", vol=0.3) => {
    if (!enabled) return;
    try {
      const c = getCtx();
      const o = c.createOscillator();
      const g = c.createGain();
      o.connect(g); g.connect(c.destination);
      o.frequency.value = freq; o.type = type;
      g.gain.setValueAtTime(vol, c.currentTime);
      g.gain.exponentialRampToValueAtTime(0.001, c.currentTime+dur);
      o.start(c.currentTime); o.stop(c.currentTime+dur);
    } catch {}
  }, [enabled]);
  const blockSwitch = useCallback(()=>{ beep(660,0.1); setTimeout(()=>beep(880,0.15),120); },[beep]);
  const countdown   = useCallback(()=>{ beep(440,0.08,"square",0.2); },[beep]);
  const complete    = useCallback(()=>{
    [0,150,300,500].forEach((d,i)=>setTimeout(()=>beep([523,659,784,1047][i],0.18),d));
  },[beep]);
  return { blockSwitch, countdown, complete };
}

// ─── Login Screen ──────────────────────────────────────────────────────────
function LoginScreen({ onLogin }) {
  const [view, setView] = useState("welcome"); // welcome | login | signup
  const [email, setEmail] = useState("");
  const [pass,  setPass]  = useState("");
  const [name,  setName]  = useState("");
  const [error, setError] = useState("");

  const mockLogin = () => {
    if (!email || !pass) { setError("Please fill in all fields."); return; }
    onLogin({ name: name || email.split("@")[0], email, avatar: null });
  };
  const mockSignup = () => {
    if (!name || !email || !pass) { setError("Please fill in all fields."); return; }
    if (pass.length < 6) { setError("Password must be at least 6 characters."); return; }
    onLogin({ name, email, avatar: null });
  };
  const socialLogin = provider => {
    onLogin({ name: `${provider} User`, email: `user@${provider.toLowerCase()}.com`, avatar: provider });
  };

  return (
    <div style={{
      width:"100vw",height:"100vh",background:"#08090f",
      display:"flex",flexDirection:"column",alignItems:"center",justifyContent:"center",
      fontFamily:"'DM Sans',sans-serif",position:"relative",overflow:"hidden"
    }}>
      <style>{`@import url('https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:wght@400;500;600&display=swap');*{box-sizing:border-box;margin:0;padding:0;}input::placeholder{color:rgba(255,255,255,0.25);}`}</style>

      {/* BG blobs */}
      <div style={{position:"absolute",top:"-10%",left:"-10%",width:"50vw",height:"50vw",borderRadius:"50%",
        background:"radial-gradient(circle,rgba(255,77,77,0.12) 0%,transparent 70%)",filter:"blur(40px)",pointerEvents:"none"}}/>
      <div style={{position:"absolute",bottom:"-10%",right:"-5%",width:"40vw",height:"40vw",borderRadius:"50%",
        background:"radial-gradient(circle,rgba(61,217,179,0.1) 0%,transparent 70%)",filter:"blur(40px)",pointerEvents:"none"}}/>
      <div style={{position:"absolute",inset:0,backgroundImage:"linear-gradient(rgba(255,255,255,0.012) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,0.012) 1px,transparent 1px)",backgroundSize:"44px 44px",pointerEvents:"none"}}/>

      <div style={{width:"100%",maxWidth:360,padding:"0 24px",position:"relative",zIndex:1}}>

        {/* Logo */}
        <div style={{textAlign:"center",marginBottom:view==="welcome"?40:28}}>
          <div style={{fontSize:42,marginBottom:6}}>🏋️</div>
          <div style={{color:"rgba(255,255,255,0.3)",fontSize:10,letterSpacing:5,fontFamily:"monospace",textTransform:"uppercase"}}>WORKOUT</div>
          <div style={{color:"#fff",fontFamily:"'Bebas Neue',sans-serif",fontSize:44,letterSpacing:3,lineHeight:1}}>TRAINER</div>
          {view==="welcome" && <div style={{color:"rgba(255,255,255,0.35)",fontSize:13,marginTop:8}}>Your AI-powered workout companion</div>}
        </div>

        {view === "welcome" && (
          <div style={{display:"flex",flexDirection:"column",gap:12}}>
            {/* Social */}
            {[
              { provider:"Google", icon:"G", bg:"#fff", color:"#1a1a1a", border:"rgba(255,255,255,0.15)" },
              { provider:"Apple",  icon:"", bg:"#fff", color:"#000",    border:"rgba(255,255,255,0.15)" },
            ].map(({provider,icon,bg,color,border})=>(
              <button key={provider} onClick={()=>socialLogin(provider)} style={{
                display:"flex",alignItems:"center",justifyContent:"center",gap:12,
                padding:"13px 20px",borderRadius:14,border:`1px solid ${border}`,
                background:bg,color,cursor:"pointer",
                fontFamily:"'DM Sans',sans-serif",fontSize:15,fontWeight:600,
                boxShadow:"0 4px 20px rgba(0,0,0,0.3)",transition:"transform 0.15s"
              }}>
                <span style={{fontWeight:700,fontSize:16}}>{icon}</span>
                Continue with {provider}
              </button>
            ))}

            <div style={{display:"flex",alignItems:"center",gap:12,margin:"4px 0"}}>
              <div style={{flex:1,height:1,background:"rgba(255,255,255,0.08)"}}/>
              <span style={{color:"rgba(255,255,255,0.25)",fontSize:12}}>or</span>
              <div style={{flex:1,height:1,background:"rgba(255,255,255,0.08)"}}/>
            </div>

            <button onClick={()=>setView("signup")} style={{
              padding:"13px",borderRadius:14,border:"none",cursor:"pointer",
              background:"linear-gradient(135deg,#FF4D4D,#FFB830)",
              color:"#fff",fontFamily:"'Bebas Neue',sans-serif",fontSize:18,letterSpacing:2,
              boxShadow:"0 6px 28px rgba(255,77,77,0.4)"
            }}>CREATE ACCOUNT</button>

            <button onClick={()=>setView("login")} style={{
              padding:"13px",borderRadius:14,border:"1px solid rgba(255,255,255,0.1)",cursor:"pointer",
              background:"transparent",color:"rgba(255,255,255,0.6)",
              fontFamily:"'DM Sans',sans-serif",fontSize:15
            }}>Sign in with email</button>

            <button onClick={()=>onLogin({name:"Guest",email:"",avatar:"guest"})} style={{
              padding:"10px",borderRadius:14,border:"none",cursor:"pointer",
              background:"transparent",color:"rgba(255,255,255,0.25)",
              fontFamily:"'DM Sans',sans-serif",fontSize:13
            }}>Continue as guest</button>
          </div>
        )}

        {(view === "login" || view === "signup") && (
          <div>
            {view==="signup" && (
              <div style={{marginBottom:12}}>
                <label style={loginLabel}>Full Name</label>
                <input value={name} onChange={e=>{setName(e.target.value);setError("");}}
                  placeholder="John Doe" style={loginInput}/>
              </div>
            )}
            <div style={{marginBottom:12}}>
              <label style={loginLabel}>Email</label>
              <input value={email} onChange={e=>{setEmail(e.target.value);setError("");}}
                type="email" placeholder="you@example.com" style={loginInput}/>
            </div>
            <div style={{marginBottom:16}}>
              <label style={loginLabel}>Password</label>
              <input value={pass} onChange={e=>{setPass(e.target.value);setError("");}}
                type="password" placeholder="••••••••" style={loginInput}/>
            </div>
            {error && <div style={{color:"#FF4D4D",fontSize:12,marginBottom:12,textAlign:"center"}}>{error}</div>}
            <button onClick={view==="login"?mockLogin:mockSignup} style={{
              width:"100%",padding:"13px",borderRadius:14,border:"none",cursor:"pointer",
              background:"linear-gradient(135deg,#FF4D4D,#FFB830)",
              color:"#fff",fontFamily:"'Bebas Neue',sans-serif",fontSize:18,letterSpacing:2,
              boxShadow:"0 6px 28px rgba(255,77,77,0.4)",marginBottom:12
            }}>{view==="login"?"SIGN IN":"CREATE ACCOUNT"}</button>
            <button onClick={()=>{setView("welcome");setError("");}} style={{
              width:"100%",padding:"10px",borderRadius:14,border:"none",cursor:"pointer",
              background:"transparent",color:"rgba(255,255,255,0.3)",fontFamily:"'DM Sans',sans-serif",fontSize:13
            }}>← Back</button>
          </div>
        )}
      </div>
    </div>
  );
}

// ─── Settings Panel ────────────────────────────────────────────────────────
function SettingsPanel({ theme, user, customColors, themeKey, soundEnabled,
  remindersEnabled, onSetPreset, onSetCustom, onToggleSound, onToggleReminders, onLogout, onClose }) {
  const t = theme;
  const [tab, setTab] = useState("account"); // account | theme | reminders

  return (
    <div style={{
      position:"fixed",inset:0,background:"rgba(0,0,0,0.72)",zIndex:300,
      display:"flex",alignItems:"flex-end",backdropFilter:"blur(10px)"
    }}>
      <div style={{
        width:"100%",maxHeight:"90vh",borderRadius:"24px 24px 0 0",
        background:t.surface,border:`1px solid ${t.border}`,
        display:"flex",flexDirection:"column",overflow:"hidden",
        boxShadow:`0 -12px 60px ${t.shadow}`
      }}>
        {/* Header */}
        <div style={{
          display:"flex",justifyContent:"space-between",alignItems:"center",
          padding:"18px 20px 0",flexShrink:0
        }}>
          <span style={{color:t.text,fontFamily:"'Bebas Neue',sans-serif",fontSize:22,letterSpacing:2}}>SETTINGS</span>
          <span onClick={onClose} style={{color:t.textSub,cursor:"pointer",fontSize:20}}>✕</span>
        </div>

        {/* Tabs */}
        <div style={{display:"flex",gap:0,padding:"12px 20px 0",borderBottom:`1px solid ${t.border}`,flexShrink:0}}>
          {[["account","👤 Account"],["theme","🎨 Theme"],["reminders","🔔 Reminders"]].map(([k,lbl])=>(
            <button key={k} onClick={()=>setTab(k)} style={{
              padding:"8px 14px",borderRadius:"10px 10px 0 0",border:"none",cursor:"pointer",
              background:tab===k?t.surfaceAlt:"transparent",
              color:tab===k?t.text:t.textSub,
              fontFamily:"'DM Sans',sans-serif",fontSize:13,fontWeight:tab===k?600:400,
              borderBottom:tab===k?`2px solid ${t.accent1}`:"2px solid transparent",
              transition:"all 0.2s"
            }}>{lbl}</button>
          ))}
        </div>

        <div style={{flex:1,overflowY:"auto",padding:"20px"}}>

          {/* ── Account Tab ── */}
          {tab==="account" && (
            <div>
              <div style={{
                display:"flex",alignItems:"center",gap:14,padding:"16px",
                borderRadius:16,background:t.surfaceAlt,border:`1px solid ${t.border}`,marginBottom:20
              }}>
                <div style={{
                  width:52,height:52,borderRadius:"50%",flexShrink:0,
                  background:`linear-gradient(135deg,${t.accent1},${t.accent2})`,
                  display:"flex",alignItems:"center",justifyContent:"center",
                  fontSize:22,fontWeight:700,color:"#fff"
                }}>
                  {user.avatar==="Google"?"G": user.avatar==="Apple"?"":
                   user.avatar==="guest"?"👤": (user.name?.[0]||"?").toUpperCase()}
                </div>
                <div>
                  <div style={{color:t.text,fontWeight:600,fontSize:16}}>{user.name}</div>
                  <div style={{color:t.textSub,fontSize:13}}>{user.email||"Guest account"}</div>
                  {user.avatar && user.avatar!=="guest" && (
                    <div style={{
                      marginTop:4,display:"inline-block",padding:"2px 8px",borderRadius:20,
                      background:`rgba(${hexToRgb(t.accent3)},0.15)`,
                      color:t.accent3,fontSize:11
                    }}>via {user.avatar}</div>
                  )}
                </div>
              </div>

              <div style={{display:"flex",flexDirection:"column",gap:10}}>
                {[
                  {label:"Edit Profile",icon:"✏️"},
                  {label:"Notifications",icon:"🔔"},
                  {label:"Privacy",icon:"🔒"},
                  {label:"Help & Support",icon:"❓"},
                ].map(item=>(
                  <div key={item.label} style={{
                    display:"flex",alignItems:"center",gap:12,padding:"13px 14px",
                    borderRadius:12,background:t.surfaceAlt,border:`1px solid ${t.border}`,cursor:"pointer"
                  }}>
                    <span style={{fontSize:18}}>{item.icon}</span>
                    <span style={{color:t.text,fontSize:14,flex:1}}>{item.label}</span>
                    <span style={{color:t.textMuted,fontSize:16}}>›</span>
                  </div>
                ))}
                <button onClick={onLogout} style={{
                  padding:"13px 14px",borderRadius:12,border:`1px solid rgba(255,77,77,0.2)`,
                  background:"rgba(255,77,77,0.06)",color:"#FF4D4D",cursor:"pointer",
                  fontFamily:"'DM Sans',sans-serif",fontSize:14,fontWeight:500,
                  display:"flex",alignItems:"center",gap:12
                }}>
                  <span>🚪</span> Sign Out
                </button>
              </div>
            </div>
          )}

          {/* ── Theme Tab ── */}
          {tab==="theme" && (
            <div>
              <div style={{display:"flex",gap:10,marginBottom:20}}>
                {["dark","light","custom"].map(m=>(
                  <button key={m} onClick={()=>{ if(m!=="custom") onSetPreset(m); }} style={{
                    flex:1,padding:"10px 0",borderRadius:12,border:"none",cursor:"pointer",
                    background:themeKey===m?t.accent1:t.surfaceAlt,
                    color:themeKey===m?"#fff":t.textSub,
                    fontFamily:"'Bebas Neue',sans-serif",fontSize:14,letterSpacing:1.5,
                    transition:"all 0.2s"
                  }}>{m.toUpperCase()}</button>
                ))}
              </div>

              {/* Preview */}
              <div style={{
                borderRadius:14,padding:16,marginBottom:20,
                background:t.isDark?"#08090f":"#f0f2f7",
                border:`1px solid ${t.border}`
              }}>
                <div style={{display:"flex",gap:8,justifyContent:"center",marginBottom:8}}>
                  {[t.accent1,t.accent2,t.accent3].map(c=>(
                    <div key={c} style={{width:30,height:30,borderRadius:"50%",background:c,
                      boxShadow:`0 4px 12px ${c}66`}}/>
                  ))}
                </div>
                <div style={{textAlign:"center",color:t.textSub,fontSize:12}}>Current accent colors</div>
              </div>

              {/* Sound toggle */}
              <div style={{
                display:"flex",alignItems:"center",justifyContent:"space-between",
                padding:"13px 14px",borderRadius:12,
                background:t.surfaceAlt,border:`1px solid ${t.border}`,marginBottom:10
              }}>
                <div style={{display:"flex",alignItems:"center",gap:10}}>
                  <span style={{fontSize:18}}>🔊</span>
                  <div>
                    <div style={{color:t.text,fontSize:14,fontWeight:500}}>Sound Effects</div>
                    <div style={{color:t.textSub,fontSize:11}}>Beeps when blocks switch</div>
                  </div>
                </div>
                <div onClick={onToggleSound} style={{
                  width:44,height:24,borderRadius:12,cursor:"pointer",
                  background:soundEnabled?t.accent1:"rgba(128,128,128,0.2)",
                  position:"relative",transition:"background 0.2s"
                }}>
                  <div style={{
                    position:"absolute",top:3,left:soundEnabled?22:3,
                    width:18,height:18,borderRadius:"50%",background:"#fff",
                    transition:"left 0.2s",boxShadow:"0 1px 4px rgba(0,0,0,0.3)"
                  }}/>
                </div>
              </div>

              {/* Custom colors */}
              <div style={{marginTop:16}}>
                <div style={{color:t.textSub,fontSize:10,letterSpacing:2,textTransform:"uppercase",fontFamily:"monospace",marginBottom:10}}>
                  CUSTOM COLORS
                </div>
                {[
                  ["Accent 1",customColors.accent1,"accent1"],
                  ["Accent 2",customColors.accent2,"accent2"],
                  ["Accent 3",customColors.accent3,"accent3"],
                  ["Background",customColors.bg,"bg"],
                  ["Surface",customColors.surface,"surface"],
                ].map(([lbl,val,key])=>(
                  <div key={key} style={{
                    display:"flex",alignItems:"center",gap:12,marginBottom:10,
                    padding:"10px 12px",borderRadius:10,background:t.surfaceAlt,border:`1px solid ${t.border}`
                  }}>
                    <div style={{width:28,height:28,borderRadius:8,background:val,
                      border:`1px solid ${t.border}`,overflow:"hidden",cursor:"pointer",position:"relative",flexShrink:0}}>
                      <input type="color" value={val}
                        onChange={e=>onSetCustom({...customColors,[key]:e.target.value})}
                        style={{position:"absolute",inset:"-4px",width:"calc(100%+8px)",height:"calc(100%+8px)",opacity:0,cursor:"pointer"}}/>
                    </div>
                    <div style={{flex:1}}>
                      <div style={{color:t.textSub,fontSize:10,letterSpacing:1,textTransform:"uppercase",fontFamily:"monospace"}}>{lbl}</div>
                      <div style={{color:t.text,fontSize:12,fontFamily:"monospace"}}>{val}</div>
                    </div>
                  </div>
                ))}
                <button onClick={()=>onSetPreset("custom")} style={{
                  width:"100%",padding:"11px",borderRadius:12,border:"none",cursor:"pointer",
                  background:t.accent1,color:"#fff",
                  fontFamily:"'Bebas Neue',sans-serif",fontSize:16,letterSpacing:1.5,
                  marginTop:4
                }}>APPLY CUSTOM THEME</button>
              </div>
            </div>
          )}

          {/* ── Reminders Tab ── */}
          {tab==="reminders" && (
            <div>
              <div style={{
                display:"flex",alignItems:"center",justifyContent:"space-between",
                padding:"13px 14px",borderRadius:12,
                background:t.surfaceAlt,border:`1px solid ${t.border}`,marginBottom:16
              }}>
                <div style={{display:"flex",alignItems:"center",gap:10}}>
                  <span style={{fontSize:18}}>🔔</span>
                  <div>
                    <div style={{color:t.text,fontSize:14,fontWeight:500}}>Rest Day Reminders</div>
                    <div style={{color:t.textSub,fontSize:11}}>Get nudged to take rest days</div>
                  </div>
                </div>
                <div onClick={onToggleReminders} style={{
                  width:44,height:24,borderRadius:12,cursor:"pointer",
                  background:remindersEnabled?t.accent3:"rgba(128,128,128,0.2)",
                  position:"relative",transition:"background 0.2s"
                }}>
                  <div style={{
                    position:"absolute",top:3,left:remindersEnabled?22:3,
                    width:18,height:18,borderRadius:"50%",background:"#fff",
                    transition:"left 0.2s",boxShadow:"0 1px 4px rgba(0,0,0,0.3)"
                  }}/>
                </div>
              </div>

              {remindersEnabled && (
                <div style={{display:"flex",flexDirection:"column",gap:10,marginBottom:16}}>
                  {["Every day at 8:00 AM","After 2 workout days","Custom schedule"].map((r,i)=>(
                    <div key={r} style={{
                      display:"flex",alignItems:"center",gap:12,padding:"13px 14px",
                      borderRadius:12,background:i===1?`rgba(${hexToRgb(t.accent3)},0.1)`:t.surfaceAlt,
                      border:`1px solid ${i===1?t.accent3+"44":t.border}`,cursor:"pointer"
                    }}>
                      <div style={{width:18,height:18,borderRadius:"50%",border:`2px solid ${i===1?t.accent3:t.border}`,
                        background:i===1?t.accent3:"transparent",flexShrink:0}}/>
                      <span style={{color:t.text,fontSize:14}}>{r}</span>
                    </div>
                  ))}
                </div>
              )}

              <div style={{
                borderRadius:14,padding:16,
                background:`rgba(${hexToRgb(t.accent2)},0.08)`,
                border:`1px solid rgba(${hexToRgb(t.accent2)},0.2)`
              }}>
                <div style={{color:t.accent2,fontWeight:600,fontSize:13,marginBottom:4}}>💡 Recovery Tip</div>
                <div style={{color:t.textSub,fontSize:13,lineHeight:1.5}}>
                  Rest days are when muscles actually grow. Aim for at least 1–2 rest days per week for best results.
                </div>
              </div>
            </div>
          )}
        </div>

        <div style={{padding:"12px 20px 20px",flexShrink:0,borderTop:`1px solid ${t.border}`}}>
          <button onClick={onClose} style={{
            width:"100%",padding:"12px",borderRadius:12,border:"none",cursor:"pointer",
            background:t.accent1,color:"#fff",
            fontFamily:"'Bebas Neue',sans-serif",fontSize:16,letterSpacing:2
          }}>DONE</button>
        </div>
      </div>
    </div>
  );
}

// ─── Workout History Panel ─────────────────────────────────────────────────
function HistoryPanel({ history, theme, onClose }) {
  const t = theme;
  const totalSecs = history.reduce((a,h)=>a+h.duration,0);
  const totalWorkouts = history.length;

  return (
    <div style={{
      position:"fixed",inset:0,background:"rgba(0,0,0,0.72)",zIndex:300,
      display:"flex",alignItems:"flex-end",backdropFilter:"blur(10px)"
    }}>
      <div style={{
        width:"100%",maxHeight:"88vh",borderRadius:"24px 24px 0 0",
        background:t.surface,border:`1px solid ${t.border}`,
        display:"flex",flexDirection:"column",overflow:"hidden",
        boxShadow:`0 -12px 60px ${t.shadow}`
      }}>
        <div style={{
          display:"flex",justifyContent:"space-between",alignItems:"center",
          padding:"18px 20px 14px",borderBottom:`1px solid ${t.border}`,flexShrink:0
        }}>
          <span style={{color:t.text,fontFamily:"'Bebas Neue',sans-serif",fontSize:22,letterSpacing:2}}>HISTORY</span>
          <span onClick={onClose} style={{color:t.textSub,cursor:"pointer",fontSize:20}}>✕</span>
        </div>

        {/* Stats row */}
        <div style={{display:"flex",gap:10,padding:"14px 16px",flexShrink:0}}>
          {[
            {label:"Workouts",value:totalWorkouts,icon:"🏋️",color:t.accent1},
            {label:"Total Time",value:`${Math.floor(totalSecs/60)}m`,icon:"⏱️",color:t.accent2},
            {label:"This Week",value:history.filter(h=>{
              const d=new Date(); d.setDate(d.getDate()-7);
              return new Date(h.date)>=d;
            }).length,icon:"📅",color:t.accent3},
          ].map(s=>(
            <div key={s.label} style={{
              flex:1,padding:"12px 10px",borderRadius:14,
              background:t.surfaceAlt,border:`1px solid ${t.border}`,textAlign:"center"
            }}>
              <div style={{fontSize:20,marginBottom:4}}>{s.icon}</div>
              <div style={{color:s.color,fontFamily:"'Bebas Neue',sans-serif",fontSize:22,lineHeight:1}}>{s.value}</div>
              <div style={{color:t.textSub,fontSize:10,marginTop:2}}>{s.label}</div>
            </div>
          ))}
        </div>

        <div style={{flex:1,overflowY:"auto",padding:"0 16px 16px"}}>
          {history.length === 0 ? (
            <div style={{textAlign:"center",padding:"40px 0",color:t.textSub,fontSize:14}}>
              <div style={{fontSize:36,marginBottom:12}}>🏁</div>
              No workouts yet. Complete your first one!
            </div>
          ) : (
            [...history].reverse().map((h,i)=>(
              <div key={i} style={{
                padding:"14px",borderRadius:14,marginBottom:10,
                background:t.surfaceAlt,border:`1px solid ${t.border}`
              }}>
                <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start",marginBottom:8}}>
                  <div>
                    <div style={{color:t.text,fontWeight:600,fontSize:14}}>{h.name}</div>
                    <div style={{color:t.textSub,fontSize:11,marginTop:2}}>{h.date}</div>
                  </div>
                  <div style={{
                    padding:"3px 10px",borderRadius:20,fontSize:11,
                    background:`rgba(${hexToRgb(t.accent3)},0.15)`,color:t.accent3
                  }}>{Math.floor(h.duration/60)}m {h.duration%60}s</div>
                </div>
                <div style={{display:"flex",gap:6,flexWrap:"wrap"}}>
                  {h.blocks.map((b,j)=>(
                    <span key={j} style={{
                      padding:"3px 9px",borderRadius:20,fontSize:11,
                      background:t.isDark?"rgba(255,255,255,0.07)":"rgba(0,0,0,0.06)",
                      color:t.textSub
                    }}>{b.emoji} {b.name}</span>
                  ))}
                </div>
              </div>
            ))
          )}
        </div>
        <div style={{padding:"12px 16px 20px",flexShrink:0,borderTop:`1px solid ${t.border}`}}>
          <button onClick={onClose} style={{
            width:"100%",padding:"12px",borderRadius:12,border:"none",cursor:"pointer",
            background:t.accent1,color:"#fff",
            fontFamily:"'Bebas Neue',sans-serif",fontSize:16,letterSpacing:2
          }}>CLOSE</button>
        </div>
      </div>
    </div>
  );
}

// ─── Edit Blocks Panel ─────────────────────────────────────────────────────
function EditPanel({ blocks, theme, onUpdate, onClose }) {
  const t = theme;
  const [lb, setLb] = useState(blocks.map(b=>({...b})));
  const [eid, setEid] = useState(null);
  const setF = (id,k,v) => setLb(p=>p.map(b=>b.id===id?{...b,[k]:v}:b));
  const addBlock = () => {
    if(lb.length>=8) return;
    const nb={id:nextId++,name:"New Exercise",detail:"10 reps",duration:30,emoji:"⚡"};
    setLb(p=>[...p,nb]); setEid(nb.id);
  };

  return (
    <div style={{
      position:"fixed",inset:0,background:"rgba(0,0,0,0.72)",zIndex:300,
      display:"flex",alignItems:"flex-end",backdropFilter:"blur(10px)"
    }}>
      <div style={{
        width:"100%",maxHeight:"92vh",borderRadius:"24px 24px 0 0",
        background:t.surface,border:`1px solid ${t.border}`,
        display:"flex",flexDirection:"column",overflow:"hidden",
        boxShadow:`0 -12px 60px ${t.shadow}`
      }}>
        <div style={{
          display:"flex",justifyContent:"space-between",alignItems:"center",
          padding:"18px 20px 14px",borderBottom:`1px solid ${t.border}`,flexShrink:0
        }}>
          <span style={{color:t.text,fontFamily:"'Bebas Neue',sans-serif",fontSize:22,letterSpacing:2}}>EDIT BLOCKS</span>
          <div style={{display:"flex",gap:10,alignItems:"center"}}>
            <button onClick={addBlock} disabled={lb.length>=8} style={{
              padding:"6px 14px",borderRadius:20,border:"none",cursor:"pointer",
              background:lb.length>=8?"rgba(128,128,128,0.1)":t.accent1,
              color:lb.length>=8?t.textMuted:"#fff",
              fontFamily:"'Bebas Neue',sans-serif",fontSize:14,letterSpacing:1
            }}>+ ADD</button>
            <span onClick={onClose} style={{color:t.textSub,cursor:"pointer",fontSize:20}}>✕</span>
          </div>
        </div>

        <div style={{flex:1,overflowY:"auto",padding:"12px 16px"}}>
          {lb.map((b)=>(
            <div key={b.id} style={{marginBottom:8}}>
              <div onClick={()=>setEid(eid===b.id?null:b.id)} style={{
                display:"flex",alignItems:"center",gap:12,padding:"12px 14px",
                borderRadius:eid===b.id?"14px 14px 0 0":14,cursor:"pointer",
                background:eid===b.id?`rgba(${hexToRgb(t.accent1)},0.1)`:t.surfaceAlt,
                border:`1px solid ${eid===b.id?t.accent1+"55":t.border}`,transition:"all 0.2s"
              }}>
                <div style={{width:36,height:36,borderRadius:10,flexShrink:0,fontSize:18,
                  background:`rgba(${hexToRgb(t.accent1)},0.1)`,
                  display:"flex",alignItems:"center",justifyContent:"center"}}>{b.emoji}</div>
                <div style={{flex:1,minWidth:0}}>
                  <div style={{color:t.text,fontWeight:600,fontSize:14,
                    whiteSpace:"nowrap",overflow:"hidden",textOverflow:"ellipsis"}}>{b.name}</div>
                  <div style={{color:t.textSub,fontSize:12}}>{b.detail} · {b.duration}s</div>
                </div>
                <div style={{display:"flex",gap:6,alignItems:"center"}}>
                  <span style={{color:t.textSub,fontSize:12}}>{eid===b.id?"▲":"▼"}</span>
                  {lb.length>1&&(
                    <div onClick={e=>{e.stopPropagation();setLb(p=>p.filter(x=>x.id!==b.id));if(eid===b.id)setEid(null);}} style={{
                      width:26,height:26,borderRadius:"50%",display:"flex",alignItems:"center",
                      justifyContent:"center",background:"rgba(255,77,77,0.12)",
                      color:"#FF4D4D",cursor:"pointer",fontSize:14,fontWeight:700
                    }}>×</div>
                  )}
                </div>
              </div>
              {eid===b.id&&(
                <div style={{
                  background:t.surfaceAlt,borderRadius:"0 0 14px 14px",padding:"14px",
                  border:`1px solid ${t.accent1}33`,borderTop:"none",marginTop:-1
                }}>
                  {[["name","Exercise Name"],["detail","Detail / Reps"]].map(([k,lbl])=>(
                    <div key={k} style={{marginBottom:10}}>
                      <label style={makeLBL(t)}>{lbl}</label>
                      <input value={b[k]} onChange={e=>setF(b.id,k,e.target.value)} style={makeINP(t,t.accent1)}/>
                    </div>
                  ))}
                  <label style={makeLBL(t)}>Duration: <span style={{color:t.accent1,fontFamily:"'Bebas Neue',sans-serif"}}>{b.duration}s</span></label>
                  <input type="range" min={5} max={180} value={b.duration}
                    onChange={e=>setF(b.id,"duration",+e.target.value)}
                    style={{width:"100%",accentColor:t.accent1,cursor:"pointer",marginBottom:12}}/>
                  <label style={makeLBL(t)}>Emoji</label>
                  <div style={{display:"flex",gap:6,flexWrap:"wrap"}}>
                    {EMOJIS.map(em=>(
                      <div key={em} onClick={()=>setF(b.id,"emoji",em)} style={{
                        fontSize:18,cursor:"pointer",padding:"3px 5px",borderRadius:8,
                        background:b.emoji===em?`rgba(${hexToRgb(t.accent1)},0.2)`:"transparent"
                      }}>{em}</div>
                    ))}
                  </div>
                </div>
              )}
            </div>
          ))}
        </div>

        <div style={{padding:"12px 16px 20px",borderTop:`1px solid ${t.border}`,display:"flex",gap:10,flexShrink:0}}>
          <button onClick={onClose} style={{...makeBTN(t),flex:1,background:t.surfaceAlt,color:t.textSub}}>Cancel</button>
          <button onClick={()=>{onUpdate(lb);onClose();}} style={{...makeBTN(t),flex:2,background:t.accent1,color:"#fff"}}>Save Changes</button>
        </div>
      </div>
    </div>
  );
}

// ─── AI Coach ──────────────────────────────────────────────────────────────
function AICoach({ theme, onApplyWorkout, open, onToggle }) {
  const t = theme;
  const [msgs, setMsgs] = useState([{
    role:"assistant",
    text:"Hey! 👋 Tell me your goal and I'll build a custom workout. Try: \"5-min HIIT\" or \"core strength\""
  }]);
  const [input, setInput] = useState("");
  const [loading, setLoading] = useState(false);
  const endRef = useRef(null);
  useEffect(()=>{ endRef.current?.scrollIntoView({behavior:"smooth"}); },[msgs,open]);

  const send = async () => {
    if(!input.trim()||loading) return;
    const txt=input.trim(); setInput(""); setLoading(true);
    setMsgs(p=>[...p,{role:"user",text:txt}]);
    try {
      const res = await fetch("https://api.anthropic.com/v1/messages",{
        method:"POST",headers:{"Content-Type":"application/json"},
        body:JSON.stringify({
          model:"claude-sonnet-4-20250514",max_tokens:1000,
          system:`You are an energetic personal trainer in a workout timer app. Build workouts with 2-6 blocks.
Each block: id (number), name, detail (e.g. "10 reps"), duration (seconds), emoji (from: ${EMOJIS.join("")}).
When asked for a workout respond with a hype message then: WORKOUT_JSON:{"blocks":[...]}
Last block = rest unless told otherwise. Be brief. No JSON for casual chat.`,
          messages:[
            ...msgs.map(m=>({role:m.role==="assistant"?"assistant":"user",content:m.text})),
            {role:"user",content:txt}
          ]
        })
      });
      const data = await res.json();
      const full = data.content?.map(c=>c.text||"").join("")||"Connection issue!";
      if(full.includes("WORKOUT_JSON:")){
        const [chat,jp]=full.split("WORKOUT_JSON:");
        try{ const p=JSON.parse(jp.trim()); setMsgs(pr=>[...pr,{role:"assistant",text:chat.trim(),workout:p.blocks}]); }
        catch{ setMsgs(pr=>[...pr,{role:"assistant",text:chat.trim()}]); }
      } else { setMsgs(p=>[...p,{role:"assistant",text:full}]); }
    } catch { setMsgs(p=>[...p,{role:"assistant",text:"Connection issue — try again!"}]); }
    setLoading(false);
  };

  return (
    <>
      {/* Top-corner toggle */}
      <button onClick={onToggle} style={{
        position:"fixed",top:14,right:20,zIndex:150,
        display:"flex",alignItems:"center",gap:7,
        padding:"7px 14px 7px 10px",borderRadius:24,border:"none",cursor:"pointer",
        background: open
          ? t.surface
          : `linear-gradient(135deg,${t.accent1},${t.accent2})`,
        color: open ? t.textSub : "#fff",
        fontFamily:"'Bebas Neue',sans-serif",fontSize:13,letterSpacing:1.5,
        boxShadow: open ? `0 4px 16px ${t.shadow}` : `0 4px 20px rgba(${hexToRgb(t.accent1)},0.5)`,
        border: open ? `1px solid ${t.border}` : "none",
        transition:"all 0.3s cubic-bezier(0.34,1.56,0.64,1)"
      }}>
        <span style={{fontSize:16}}>{open?"✕":"🤖"}</span>
        {open?"CLOSE":"AI COACH"}
      </button>

      {/* Slide-up panel */}
      <div style={{
        position:"fixed",bottom:0,left:0,right:0,height:290,zIndex:140,
        background:t.surface,borderTop:`1px solid ${t.border}`,
        transform:open?"translateY(0)":"translateY(100%)",
        transition:"transform 0.42s cubic-bezier(0.16,1,0.3,1)",
        display:"flex",flexDirection:"column"
      }}>
        <div style={{
          padding:"8px 16px 6px",borderBottom:`1px solid ${t.border}`,flexShrink:0,
          display:"flex",alignItems:"center",gap:8
        }}>
          <div style={{width:7,height:7,borderRadius:"50%",background:t.accent3,
            boxShadow:`0 0 6px ${t.accent3}`}}/>
          <span style={{color:t.textSub,fontSize:10,letterSpacing:2,textTransform:"uppercase",fontFamily:"monospace"}}>
            AI COACH
          </span>
        </div>
        <div style={{flex:1,overflowY:"auto",padding:"10px 16px 4px",display:"flex",flexDirection:"column",gap:8}}>
          {msgs.map((m,i)=>(
            <div key={i} style={{display:"flex",flexDirection:"column",alignItems:m.role==="user"?"flex-end":"flex-start"}}>
              <div style={{
                maxWidth:"82%",padding:"8px 13px",
                borderRadius:m.role==="user"?"14px 14px 4px 14px":"14px 14px 14px 4px",
                background:m.role==="user"?t.accent1:t.surfaceAlt,
                color:m.role==="user"?"#fff":t.text,
                fontSize:13,lineHeight:1.55,fontFamily:"'DM Sans',sans-serif"
              }}>{m.text}</div>
              {m.workout&&(
                <button onClick={()=>{onApplyWorkout(m.workout);onToggle();}} style={{
                  marginTop:5,padding:"4px 12px",borderRadius:20,cursor:"pointer",
                  border:`1px solid ${t.accent3}`,background:"transparent",
                  color:t.accent3,fontSize:12,fontFamily:"'DM Sans',sans-serif"
                }}>✨ Apply workout</button>
              )}
            </div>
          ))}
          {loading&&(
            <div style={{display:"flex",gap:4,padding:"4px 8px"}}>
              {[0,1,2].map(i=>(
                <div key={i} style={{width:6,height:6,borderRadius:"50%",background:t.accent3,
                  animation:`bounce 1s ease-in-out ${i*0.15}s infinite`}}/>
              ))}
            </div>
          )}
          <div ref={endRef}/>
        </div>
        <div style={{padding:"8px 12px 14px",display:"flex",gap:8}}>
          <input value={input} onChange={e=>setInput(e.target.value)}
            onKeyDown={e=>e.key==="Enter"&&send()}
            placeholder="Ask your AI coach..."
            style={{
              flex:1,background:t.surfaceAlt,border:`1px solid ${t.border}`,
              borderRadius:22,padding:"9px 16px",color:t.text,fontSize:13,
              fontFamily:"'DM Sans',sans-serif",outline:"none"
            }}/>
          <button onClick={send} disabled={loading} style={{
            width:40,height:40,borderRadius:"50%",border:"none",flexShrink:0,
            cursor:loading?"default":"pointer",
            background:loading?t.surfaceAlt:`linear-gradient(135deg,${t.accent1},${t.accent2})`,
            color:"#fff",fontSize:18,display:"flex",alignItems:"center",justifyContent:"center",
            boxShadow:loading?"none":`0 4px 14px rgba(${hexToRgb(t.accent1)},0.4)`,
            transition:"all 0.2s"
          }}>↑</button>
        </div>
      </div>
    </>
  );
}

// ─── Block Card ────────────────────────────────────────────────────────────
function BlockCard({ block, index, activeIndex, running, theme, onJump }) {
  const t = theme;
  const offset = index - activeIndex;
  const isActive = offset === 0;
  const col = [t.accent1,t.accent2,t.accent3][index%3];
  return (
    <div onClick={()=>!isActive&&!running&&onJump(index)} style={{
      position:"absolute",width:"clamp(190px,52vw,250px)",
      transform:`translateX(${offset*108}%) scale(${isActive?1:0.79})`,
      opacity:Math.abs(offset)<=1?(isActive?1:0.4):0,
      zIndex:isActive?10:4,
      transition:"all 0.45s cubic-bezier(0.34,1.1,0.64,1)",
      cursor:!isActive&&!running?"pointer":"default",
      pointerEvents:Math.abs(offset)<=1?"auto":"none"
    }}>
      <div style={{
        borderRadius:20,padding:"14px 16px",
        background:isActive
          ?`linear-gradient(145deg,rgba(${hexToRgb(col)},${t.isDark?0.18:0.12}) 0%,rgba(${hexToRgb(col)},${t.isDark?0.06:0.03}) 100%)`
          :t.surfaceAlt,
        border:`1.5px solid ${isActive?col+"66":t.border}`,
        boxShadow:isActive?`0 8px 36px rgba(${hexToRgb(col)},0.2)`:"none",
        backdropFilter:"blur(12px)"
      }}>
        <div style={{display:"flex",alignItems:"center",gap:10,marginBottom:8}}>
          <div style={{width:38,height:38,borderRadius:10,flexShrink:0,
            background:`rgba(${hexToRgb(col)},0.15)`,border:`1px solid rgba(${hexToRgb(col)},0.3)`,
            display:"flex",alignItems:"center",justifyContent:"center",fontSize:19}}>{block.emoji}</div>
          <div style={{minWidth:0}}>
            <div style={{color:t.text,fontFamily:"'Bebas Neue',sans-serif",
              fontSize:18,letterSpacing:1.2,lineHeight:1,
              whiteSpace:"nowrap",overflow:"hidden",textOverflow:"ellipsis"}}>{block.name}</div>
            <div style={{color:t.textSub,fontSize:11,marginTop:1}}>{block.detail}</div>
          </div>
        </div>
        <div style={{display:"flex",justifyContent:"space-between",alignItems:"center"}}>
          <span style={{color:col,fontFamily:"'Bebas Neue',sans-serif",fontSize:24}}>{block.duration}s</span>
          <div style={{
            width:7,height:7,borderRadius:"50%",
            background:isActive&&running?col:t.isDark?"rgba(255,255,255,0.1)":"rgba(0,0,0,0.1)",
            boxShadow:isActive&&running?`0 0 8px ${col}`:"none",
            animation:isActive&&running?"pulse 1.5s ease-in-out infinite":"none"
          }}/>
        </div>
      </div>
    </div>
  );
}

// ─── Main App ──────────────────────────────────────────────────────────────
export default function WorkoutApp() {
  const [user, setUser]             = useState(null);
  const [themeKey, setThemeKey]     = useState("dark");
  const [customColors, setCustomColors] = useState({
    accent1:"#9B5DE5",accent2:"#F15BB5",accent3:"#00BBF9",bg:"#0f0f23",surface:"#1a1a35"
  });
  const [soundEnabled, setSoundEnabled]       = useState(true);
  const [remindersEnabled, setRemindersEnabled] = useState(false);
  const [showSettings, setShowSettings]       = useState(false);
  const [showEdit, setShowEdit]               = useState(false);
  const [showHistory, setShowHistory]         = useState(false);
  const [aiOpen, setAiOpen]                   = useState(false);

  const [blocks, setBlocks]       = useState(DEFAULT_BLOCKS);
  const [activeIdx, setActiveIdx] = useState(0);
  const [timeLeft, setTimeLeft]   = useState(DEFAULT_BLOCKS[0].duration);
  const [running, setRunning]     = useState(false);
  const [done, setDone]           = useState(false);
  const [history, setHistory]     = useState([]);
  const [workoutStart, setWorkoutStart] = useState(null);
  const intervalRef = useRef(null);

  const theme = (() => {
    if (themeKey==="dark")  return THEMES.dark;
    if (themeKey==="light") return THEMES.light;
    return { ...THEMES.dark, bg:customColors.bg, surface:customColors.surface,
      surfaceAlt:customColors.surface+"cc", accent1:customColors.accent1,
      accent2:customColors.accent2, accent3:customColors.accent3 };
  })();
  const t = theme;
  const accentColors = [t.accent1,t.accent2,t.accent3];
  const cur = blocks[activeIdx]||blocks[0];
  const curColor = accentColors[activeIdx%3];

  const sound = useSound(soundEnabled);

  const stop  = useCallback(()=>{ clearInterval(intervalRef.current); setRunning(false); },[]);
  const reset = useCallback(()=>{ stop(); setActiveIdx(0); setTimeLeft(blocks[0]?.duration||30); setDone(false); },[blocks,stop]);

  // Save workout to history when done
  useEffect(()=>{
    if(done && workoutStart){
      const elapsed = Math.floor((Date.now()-workoutStart)/1000);
      const entry = {
        name: blocks.length===3 && blocks[2].name==="Rest"
          ? `${blocks[0].name} & ${blocks[1].name}`
          : blocks.map(b=>b.name).join(" + "),
        date: new Date().toLocaleDateString("en-US",{weekday:"short",month:"short",day:"numeric",hour:"2-digit",minute:"2-digit"}),
        duration: elapsed,
        blocks: [...blocks]
      };
      setHistory(p=>[...p, entry]);
      sound.complete();
      setWorkoutStart(null);
    }
  },[done]);

  useEffect(()=>{
    if(!running) return;
    intervalRef.current = setInterval(()=>{
      setTimeLeft(prev=>{
        if(prev<=1){
          const next=activeIdx+1;
          if(next>=blocks.length){
            clearInterval(intervalRef.current); setRunning(false); setDone(true); return 0;
          }
          sound.blockSwitch();
          setActiveIdx(next);
          return blocks[next].duration;
        }
        if(prev<=4) sound.countdown();
        return prev-1;
      });
    },1000);
    return ()=>clearInterval(intervalRef.current);
  },[running,activeIdx,blocks,sound]);

  useEffect(()=>{ if(!running) setTimeLeft(blocks[activeIdx]?.duration||30); },[activeIdx,blocks,running]);

  const startWorkout = () => { setWorkoutStart(Date.now()); setRunning(true); };

  const applyWorkout = w => {
    stop();
    const mapped = w.map((b,i)=>({...b,id:nextId++}));
    setBlocks(mapped); setActiveIdx(0); setTimeLeft(mapped[0].duration); setDone(false);
  };

  const jumpTo = i => { if(!running){ setActiveIdx(i); setTimeLeft(blocks[i].duration); } };

  const R=72, circ=2*Math.PI*R;
  const prog = done ? 1 : 1-timeLeft/(cur?.duration||1);

  if(!user) return <LoginScreen onLogin={setUser}/>;

  return (
    <div style={{
      width:"100vw",height:"100vh",overflow:"hidden",background:t.bg,
      display:"flex",flexDirection:"column",fontFamily:"'DM Sans',sans-serif",
      position:"relative",transition:"background 0.5s"
    }}>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:wght@400;500;600&display=swap');
        *{box-sizing:border-box;margin:0;padding:0;}
        @keyframes bounce{0%,100%{transform:translateY(0)}50%{transform:translateY(-5px)}}
        @keyframes pulse{0%,100%{opacity:1}50%{opacity:0.3}}
        @keyframes fadeUp{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:translateY(0)}}
        ::-webkit-scrollbar{width:3px}
        ::-webkit-scrollbar-thumb{border-radius:2px;background:rgba(128,128,128,0.2)}
        input::placeholder{color:rgba(128,128,128,0.4);}
      `}</style>

      {/* BG glow + grid */}
      <div style={{position:"fixed",inset:0,pointerEvents:"none",zIndex:0}}>
        <div style={{
          position:"absolute",top:"35%",left:"50%",transform:"translate(-50%,-50%)",
          width:"65vw",height:"65vw",borderRadius:"50%",filter:"blur(55px)",
          background:`radial-gradient(circle,rgba(${hexToRgb(curColor)},0.1) 0%,transparent 68%)`,
          transition:"background 0.8s"
        }}/>
        <div style={{position:"absolute",inset:0,
          backgroundImage:`linear-gradient(${t.gridLine} 1px,transparent 1px),linear-gradient(90deg,${t.gridLine} 1px,transparent 1px)`,
          backgroundSize:"44px 44px"}}/>
      </div>

      {/* ── Top bar ── */}
      <div style={{
        display:"flex",alignItems:"center",justifyContent:"space-between",
        padding:"14px 20px 0",position:"relative",zIndex:10,flexShrink:0
      }}>
        {/* Left: title */}
        <div>
          <div style={{color:t.textMuted,fontSize:9,letterSpacing:4,fontFamily:"monospace",textTransform:"uppercase",marginBottom:1}}>
            WORKOUT TRAINER
          </div>
          <div style={{color:t.text,fontFamily:"'Bebas Neue',sans-serif",fontSize:24,letterSpacing:2,lineHeight:1,animation:"fadeUp 0.3s ease"}}>
            {done?"COMPLETE 🎉":cur?.name}
          </div>
        </div>

        {/* Right: AI Coach + action buttons */}
        <div style={{display:"flex",gap:8,alignItems:"center"}}>
          {/* AI Coach button — top corner */}
          <button onClick={()=>setAiOpen(p=>!p)} style={{
            display:"flex",alignItems:"center",gap:7,
            padding:"7px 13px 7px 10px",borderRadius:22,border:"none",cursor:"pointer",
            background:aiOpen?t.surface:`linear-gradient(135deg,${t.accent1},${t.accent2})`,
            color:aiOpen?t.textSub:"#fff",
            fontFamily:"'Bebas Neue',sans-serif",fontSize:12,letterSpacing:1.5,
            boxShadow:aiOpen?`0 2px 12px ${t.shadow}`:`0 4px 18px rgba(${hexToRgb(t.accent1)},0.45)`,
            border:aiOpen?`1px solid ${t.border}`:"none",
            transition:"all 0.3s cubic-bezier(0.34,1.56,0.64,1)"
          }}>
            <span style={{fontSize:15}}>{aiOpen?"✕":"🤖"}</span>
            {aiOpen?"CLOSE":"AI COACH"}
          </button>

          {/* History */}
          <button onClick={()=>setShowHistory(true)} style={{
            width:34,height:34,borderRadius:"50%",border:`1px solid ${t.border}`,
            background:t.surface,cursor:"pointer",fontSize:15,
            display:"flex",alignItems:"center",justifyContent:"center",
            boxShadow:`0 2px 10px ${t.shadow}`
          }}>📋</button>

          {/* Edit */}
          <button onClick={()=>{stop();setShowEdit(true);}} style={{
            width:34,height:34,borderRadius:"50%",border:`1px solid ${t.border}`,
            background:t.surface,cursor:"pointer",fontSize:15,
            display:"flex",alignItems:"center",justifyContent:"center",
            boxShadow:`0 2px 10px ${t.shadow}`
          }}>✏️</button>

          {/* Settings */}
          <button onClick={()=>setShowSettings(true)} style={{
            width:34,height:34,borderRadius:"50%",border:`1px solid ${t.border}`,
            background:t.surface,cursor:"pointer",fontSize:15,
            display:"flex",alignItems:"center",justifyContent:"center",
            boxShadow:`0 2px 10px ${t.shadow}`
          }}>⚙️</button>
        </div>
      </div>

      {/* Progress dots */}
      <div style={{display:"flex",gap:5,justifyContent:"center",padding:"10px 0 0",position:"relative",zIndex:10}}>
        {blocks.map((_,i)=>(
          <div key={i} onClick={()=>!running&&jumpTo(i)} style={{
            height:5,width:i===activeIdx?20:5,borderRadius:3,
            background:i===activeIdx?accentColors[i%3]:t.isDark?"rgba(255,255,255,0.15)":"rgba(0,0,0,0.15)",
            cursor:running?"default":"pointer",transition:"all 0.35s"
          }}/>
        ))}
      </div>

      {/* ── Timer ── */}
      <div style={{
        flex:1,display:"flex",flexDirection:"column",alignItems:"center",
        justifyContent:"center",position:"relative",zIndex:10,gap:10
      }}>
        <div style={{position:"relative",width:186,height:186}}>
          <svg width={186} height={186} style={{transform:"rotate(-90deg)"}}>
            <defs>
              <linearGradient id="arcG" x1="0%" y1="0%" x2="100%" y2="0%">
                <stop offset="0%" stopColor={curColor}/>
                <stop offset="100%" stopColor={curColor} stopOpacity="0.3"/>
              </linearGradient>
            </defs>
            <circle cx={93} cy={93} r={R} fill="none"
              stroke={t.isDark?"rgba(255,255,255,0.05)":"rgba(0,0,0,0.06)"} strokeWidth={11}/>
            <circle cx={93} cy={93} r={R} fill="none" stroke="url(#arcG)" strokeWidth={11}
              strokeDasharray={circ} strokeDashoffset={circ*(1-prog)}
              strokeLinecap="round" style={{transition:"stroke-dashoffset 1s linear,stroke 0.6s"}}/>
          </svg>
          <div style={{position:"absolute",inset:0,display:"flex",flexDirection:"column",
            alignItems:"center",justifyContent:"center",gap:2}}>
            <div style={{fontSize:30,lineHeight:1}}>{cur?.emoji}</div>
            <div style={{color:t.text,fontFamily:"'Bebas Neue',sans-serif",
              fontSize:timeLeft>=100?44:54,lineHeight:1,
              textShadow:`0 0 40px rgba(${hexToRgb(curColor)},0.6)`}}>
              {done?"✓":timeLeft}
            </div>
            <div style={{color:t.textSub,fontSize:9,letterSpacing:3,textTransform:"uppercase"}}>
              {done?"done":"sec"}
            </div>
          </div>
        </div>

        <div style={{color:t.textSub,fontSize:13,animation:"fadeUp 0.3s ease"}}>{cur?.detail}</div>

        <div style={{display:"flex",gap:12,alignItems:"center",marginTop:4}}>
          <button onClick={reset} style={makeCircBtn(t)}>↺</button>
          <button onClick={()=>done?reset():running?stop():startWorkout()} style={{
            padding:"0 28px",height:46,borderRadius:23,border:"none",cursor:"pointer",
            background:(!running&&!done)?`linear-gradient(135deg,${t.accent1},${t.accent2})`:t.surfaceAlt,
            color:(!running&&!done)?"#fff":t.text,
            fontFamily:"'Bebas Neue',sans-serif",fontSize:19,letterSpacing:2,minWidth:136,
            boxShadow:(!running&&!done)?`0 6px 28px rgba(${hexToRgb(t.accent1)},0.4)`:"none",
            transition:"all 0.25s",
            border:(running||done)?`1px solid ${t.border}`:"none"
          }}>{done?"RESTART":running?"⏸  PAUSE":"▶  START"}</button>
          <button onClick={()=>{const n=(activeIdx+1)%blocks.length;setActiveIdx(n);setTimeLeft(blocks[n].duration);}}
            style={makeCircBtn(t)}>⏭</button>
        </div>
      </div>

      {/* ── Block carousel ── */}
      <div style={{
        position:"relative",zIndex:10,flexShrink:0,
        paddingBottom:aiOpen?300:22,
        transition:"padding-bottom 0.42s cubic-bezier(0.16,1,0.3,1)"
      }}>
        <div style={{textAlign:"center",marginBottom:8}}>
          <span style={{color:t.textMuted,fontSize:9,letterSpacing:3,textTransform:"uppercase",fontFamily:"monospace"}}>
            {running?"TAP ⏭ TO SKIP":"← TAP SIDE TO JUMP  •  ✏️ TO CUSTOMIZE →"}
          </span>
        </div>
        <div style={{position:"relative",height:110,display:"flex",alignItems:"center",justifyContent:"center",overflow:"visible"}}>
          {blocks.map((block,i)=>(
            <BlockCard key={block.id} block={block} index={i} activeIndex={activeIdx}
              running={running} theme={t} onJump={jumpTo}/>
          ))}
        </div>
      </div>

      {/* AI Coach panel (inline, not floating button) */}
      <div style={{
        position:"fixed",bottom:0,left:0,right:0,height:290,zIndex:140,
        background:t.surface,borderTop:`1px solid ${t.border}`,
        transform:aiOpen?"translateY(0)":"translateY(100%)",
        transition:"transform 0.42s cubic-bezier(0.16,1,0.3,1)",
        display:"flex",flexDirection:"column"
      }}>
        <div style={{padding:"8px 16px 6px",borderBottom:`1px solid ${t.border}`,flexShrink:0,
          display:"flex",alignItems:"center",justifyContent:"space-between"}}>
          <div style={{display:"flex",alignItems:"center",gap:8}}>
            <div style={{width:7,height:7,borderRadius:"50%",background:t.accent3,boxShadow:`0 0 6px ${t.accent3}`}}/>
            <span style={{color:t.textSub,fontSize:10,letterSpacing:2,textTransform:"uppercase",fontFamily:"monospace"}}>AI COACH</span>
          </div>
        </div>
        <AICoachChat theme={t} onApplyWorkout={(w)=>{applyWorkout(w);setAiOpen(false);}}/>
      </div>

      {/* Panels */}
      {showSettings && (
        <SettingsPanel theme={t} user={user} customColors={customColors} themeKey={themeKey}
          soundEnabled={soundEnabled} remindersEnabled={remindersEnabled}
          onSetPreset={k=>setThemeKey(k)} onSetCustom={c=>{setCustomColors(c);setThemeKey("custom");}}
          onToggleSound={()=>setSoundEnabled(p=>!p)} onToggleReminders={()=>setRemindersEnabled(p=>!p)}
          onLogout={()=>{setUser(null);setShowSettings(false);}} onClose={()=>setShowSettings(false)}/>
      )}
      {showEdit && (
        <EditPanel blocks={blocks} theme={t}
          onUpdate={b=>{setBlocks(b);setActiveIdx(0);setTimeLeft(b[0].duration);setDone(false);}}
          onClose={()=>setShowEdit(false)}/>
      )}
      {showHistory && <HistoryPanel history={history} theme={t} onClose={()=>setShowHistory(false)}/>}
    </div>
  );
}

// ─── AI Coach Chat (inline) ────────────────────────────────────────────────
function AICoachChat({ theme, onApplyWorkout }) {
  const t = theme;
  const [msgs, setMsgs] = useState([{
    role:"assistant",
    text:"Hey! 👋 Tell me your goal and I'll build a custom workout. Try: \"5-min HIIT\" or \"core strength\""
  }]);
  const [input, setInput] = useState("");
  const [loading, setLoading] = useState(false);
  const endRef = useRef(null);
  useEffect(()=>{ endRef.current?.scrollIntoView({behavior:"smooth"}); },[msgs]);

  const send = async () => {
    if(!input.trim()||loading) return;
    const txt=input.trim(); setInput(""); setLoading(true);
    setMsgs(p=>[...p,{role:"user",text:txt}]);
    try {
      const res = await fetch("https://api.anthropic.com/v1/messages",{
        method:"POST",headers:{"Content-Type":"application/json"},
        body:JSON.stringify({
          model:"claude-sonnet-4-20250514",max_tokens:1000,
          system:`You are an energetic personal trainer in a workout timer app. Build workouts with 2-6 blocks.
Each block: id (number), name, detail (e.g. "10 reps"), duration (seconds), emoji (from: ${EMOJIS.join("")}).
When asked respond with hype message then: WORKOUT_JSON:{"blocks":[...]}
Last block = rest unless told otherwise. Be brief. No JSON for casual chat.`,
          messages:[
            ...msgs.map(m=>({role:m.role==="assistant"?"assistant":"user",content:m.text})),
            {role:"user",content:txt}
          ]
        })
      });
      const data = await res.json();
      const full = data.content?.map(c=>c.text||"").join("")||"Connection issue!";
      if(full.includes("WORKOUT_JSON:")){
        const [chat,jp]=full.split("WORKOUT_JSON:");
        try{ const p=JSON.parse(jp.trim()); setMsgs(pr=>[...pr,{role:"assistant",text:chat.trim(),workout:p.blocks}]); }
        catch{ setMsgs(pr=>[...pr,{role:"assistant",text:chat.trim()}]); }
      } else { setMsgs(p=>[...p,{role:"assistant",text:full}]); }
    } catch { setMsgs(p=>[...p,{role:"assistant",text:"Connection issue — try again!"}]); }
    setLoading(false);
  };

  return (
    <>
      <div style={{flex:1,overflowY:"auto",padding:"10px 16px 4px",display:"flex",flexDirection:"column",gap:8}}>
        {msgs.map((m,i)=>(
          <div key={i} style={{display:"flex",flexDirection:"column",alignItems:m.role==="user"?"flex-end":"flex-start"}}>
            <div style={{
              maxWidth:"82%",padding:"8px 13px",
              borderRadius:m.role==="user"?"14px 14px 4px 14px":"14px 14px 14px 4px",
              background:m.role==="user"?t.accent1:t.surfaceAlt,
              color:m.role==="user"?"#fff":t.text,
              fontSize:13,lineHeight:1.55,fontFamily:"'DM Sans',sans-serif"
            }}>{m.text}</div>
            {m.workout&&(
              <button onClick={()=>onApplyWorkout(m.workout)} style={{
                marginTop:5,padding:"4px 12px",borderRadius:20,cursor:"pointer",
                border:`1px solid ${t.accent3}`,background:"transparent",
                color:t.accent3,fontSize:12,fontFamily:"'DM Sans',sans-serif"
              }}>✨ Apply workout</button>
            )}
          </div>
        ))}
        {loading&&(
          <div style={{display:"flex",gap:4,padding:"4px 8px"}}>
            {[0,1,2].map(i=>(
              <div key={i} style={{width:6,height:6,borderRadius:"50%",background:t.accent3,
                animation:`bounce 1s ease-in-out ${i*0.15}s infinite`}}/>
            ))}
          </div>
        )}
        <div ref={endRef}/>
      </div>
      <div style={{padding:"8px 12px 14px",display:"flex",gap:8}}>
        <input value={input} onChange={e=>setInput(e.target.value)}
          onKeyDown={e=>e.key==="Enter"&&send()}
          placeholder="Ask your AI coach..."
          style={{
            flex:1,background:t.surfaceAlt,border:`1px solid ${t.border}`,
            borderRadius:22,padding:"9px 16px",color:t.text,fontSize:13,
            fontFamily:"'DM Sans',sans-serif",outline:"none"
          }}/>
        <button onClick={send} disabled={loading} style={{
          width:40,height:40,borderRadius:"50%",border:"none",flexShrink:0,
          cursor:loading?"default":"pointer",
          background:loading?t.surfaceAlt:`linear-gradient(135deg,${t.accent1},${t.accent2})`,
          color:"#fff",fontSize:18,display:"flex",alignItems:"center",justifyContent:"center",
          boxShadow:loading?"none":`0 4px 14px rgba(${hexToRgb(t.accent1)},0.4)`,
          transition:"all 0.2s"
        }}>↑</button>
      </div>
    </>
  );
}

// ─── Style helpers ──────────────────────────────────────────────────────────
const makeLBL = t=>({display:"block",color:t.textSub,fontSize:9,letterSpacing:2,textTransform:"uppercase",marginBottom:5,fontFamily:"monospace"});
const makeINP = (t,accent)=>({width:"100%",background:t.isDark?"rgba(255,255,255,0.05)":"rgba(0,0,0,0.04)",border:`1px solid ${accent}44`,borderRadius:10,padding:"8px 11px",color:t.text,fontSize:13,fontFamily:"'DM Sans',sans-serif",outline:"none",marginBottom:0});
const makeBTN = t=>({padding:"10px 16px",borderRadius:12,border:"none",cursor:"pointer",fontFamily:"'Bebas Neue',sans-serif",fontSize:15,letterSpacing:1,transition:"all 0.2s"});
const makeCircBtn = t=>({width:42,height:42,borderRadius:"50%",cursor:"pointer",background:t.surfaceAlt,border:`1px solid ${t.border}`,color:t.textSub,fontSize:17,display:"flex",alignItems:"center",justifyContent:"center"});

const loginLabel = {display:"block",color:"rgba(255,255,255,0.4)",fontSize:10,letterSpacing:2,textTransform:"uppercase",marginBottom:6,fontFamily:"monospace"};
const loginInput = {width:"100%",background:"rgba(255,255,255,0.06)",border:"1px solid rgba(255,255,255,0.1)",borderRadius:12,padding:"12px 14px",color:"#fff",fontSize:14,fontFamily:"'DM Sans',sans-serif",outline:"none"};
