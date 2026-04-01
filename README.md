import React, { useState, useEffect, useRef } from 'react';
import { 
  ChevronLeft, ChevronRight, Plus, Trash2, Settings, Clock, Play, Pause, RotateCcw 
} from 'lucide-react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInAnonymously, onAuthStateChanged } from 'firebase/auth';
import { getFirestore, doc, setDoc, onSnapshot, collection } from 'firebase/firestore';

// Firebase 설정 (기존과 동일)
const firebaseConfig = {
  apiKey: "AIzaSyBv14g9crV8vGbobK5cdVxwqlrr0EiM0fA",
  authDomain: "bokk-55eae.firebaseapp.com",
  projectId: "bokk-55eae",
  storageBucket: "bokk-55eae.firebasestorage.app",
  messagingSenderId: "757990079253",
  appId: "1:757990079253:web:f3dbf171b2137f436bc71c",
  measurementId: "G-2PMDNT4LM2"
};

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const APP_ID = 'planner-app-v1';

const App = () => {
  const [user, setUser] = useState(null);
  const [view, setView] = useState('daily');
  const [records, setRecords] = useState({});
  const [loading, setLoading] = useState(true);
  const [dDayTarget, setDDayTarget] = useState('');
  
  const getTodayStr = () => {
    const d = new Date();
    return `${d.getFullYear()}${String(d.getMonth() + 1).padStart(2, '0')}${String(d.getDate()).padStart(2, '0')}`;
  };

  const [currentDate, setCurrentDate] = useState(getTodayStr());
  const [isTimerRunning, setIsTimerRunning] = useState(false);
  const [seconds, setSeconds] = useState(0);
  const timerRef = useRef(null);

  const currentRecord = records[currentDate] || { 
    date: currentDate, resolution: "", todos: [], totalTime: 0 
  };

  // --- Auth & Data Sync ---
  useEffect(() => {
    let unsubDDay, unsubRecords;

   const unsubAuth = onAuthStateChanged(auth, async (currentUser) => {
      if (currentUser) {
        setUser(currentUser);
        
        // D-Day 감시
  unsubDDay = onSnapshot(doc(db, 'artifacts', APP_ID, 'users', currentUser.uid, 'settings', 'dday'), (s) => {
          if (s.exists()) setDDayTarget(s.data().target || '');
        });

        // Records 감시
  unsubRecords = onSnapshot(collection(db, 'artifacts', APP_ID, 'users', currentUser.uid, 'records'), (qs) => {
          const data = {};
          qs.forEach(d => data[d.id] = d.data());
          setRecords(data);
          setLoading(false);
        });
      } else {
        signInAnonymously(auth).catch(console.error);
      }
    });

  return () => {
      if (unsubAuth) unsubAuth();
      if (unsubDDay) unsubDDay();
      if (unsubRecords) unsubRecords();
    };
  }, []);

  // 날짜 바뀔 때 타이머 초기화
  useEffect(() => {
    setSeconds(currentRecord.totalTime || 0);
    setIsTimerRunning(false);
    if (timerRef.current) clearInterval(timerRef.current);
  }, [currentDate]);

  // --- Functions ---
  const saveRecord = async (updates) => {
    if (!user) return;
    const ref = doc(db, 'artifacts', APP_ID, 'users', user.uid, 'records', currentDate);
    await setDoc(ref, updates, { merge: true });
  };

  const handleDDayChange = async (val) => {
    setDDayTarget(val);
    if (user) await setDoc(doc(db, 'artifacts', APP_ID, 'users', user.uid, 'settings', 'dday'), { target: val });
  };

  const toggleTimer = () => {
    if (isTimerRunning) {
      clearInterval(timerRef.current);
      saveRecord({ totalTime: seconds });
    } else {
      timerRef.current = setInterval(() => setSeconds(p => p + 1), 1000);
    }
    setIsTimerRunning(!isTimerRunning);
  };

  // --- Todo Handlers (추가됨) ---
  const addTodo = () => {
    const newList = [...currentRecord.todos, { id: Date.now(), text: "", completed: false }];
    saveRecord({ todos: newList });
  };

  const updateTodo = (id, text) => {
    const newList = currentRecord.todos.map(t => t.id === id ? { ...t, text } : t);
    saveRecord({ todos: newList });
  };

  const toggleTodo = (id) => {
    const newList = currentRecord.todos.map(t => t.id === id ? { ...t, completed: !t.completed } : t);
    saveRecord({ todos: newList });
  };

  const removeTodo = (id) => {
    const newList = currentRecord.todos.filter(t => t.id !== id);
    saveRecord({ todos: newList });
  };

  // --- UI Utils ---
  const formatDisplayDate = (s) => {
    const d = new Date(s.replace(/(\d{4})(\d{2})(\d{2})/, '$1-$2-$3'));
    return `${s.substring(0,4)}/${s.substring(4,6)}/${s.substring(6,8)} (${["일","월","화","수","목","금","토"][d.getDay()]})`;
  };

  if (loading) return <div className="h-screen flex items-center justify-center">데이터를 불러오는 중...</div>;

  return (
    <div className="h-screen bg-[#F0F9FF] flex items-center justify-center p-4">
      {/* 여기에 기존에 작성하셨던 return 내부의 JSX를 그대로 넣으시면 됩니다. 
         단, addTodo, toggleTodo, removeTodo 등은 위에서 정의한 함수를 연결하세요!
      */}
      <div className="bg-white p-6 rounded-lg shadow-xl">
          <h1 className="text-2xl font-bold mb-4">{formatDisplayDate(currentDate)}</h1>
          <button onClick={addTodo} className="bg-blue-500 text-white p-2 rounded">할 일 추가</button>
          <div className="mt-4">
             {currentRecord.todos.map(todo => (
               <div key={todo.id} className="flex gap-2 mb-2">
                 <input type="checkbox" checked={todo.completed} onChange={() => toggleTodo(todo.id)} />
                 <input value={todo.text} onChange={(e) => updateTodo(todo.id, e.target.value)} className="border-b" />
                 <button onClick={() => removeTodo(todo.id)}><Trash2 size={16}/></button>
               </div>
             ))}
          </div>
      </div>
    </div>
  );
};

export default App;
