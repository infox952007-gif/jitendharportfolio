```react
import React, { useState, useEffect, useRef } from 'react';
import { initializeApp } from 'firebase/app';
import {
  getAuth,
  signInAnonymously,
  signInWithCustomToken,
  onAuthStateChanged,
} from 'firebase/auth';
import {
  getFirestore,
  doc,
  setDoc,
  addDoc,
  updateDoc,
  deleteDoc,
  onSnapshot,
  collection,
} from 'firebase/firestore';
import {
  Play,
  X,
  Lock,
  Unlock,
  Upload,
  Trash2,
  Edit3,
  Plus,
  ArrowUp,
  ArrowDown,
  Eye,
  EyeOff,
  Instagram,
  Youtube,
  MessageCircle,
  Mail,
  Star,
  Check,
  Image as ImageIcon,
  Film,
  Settings,
  User,
  LogOut,
  ExternalLink,
  AlertCircle,
} from 'lucide-react';

// ============================================================================
// FIREBASE INITIALIZATION (OUTSIDE COMPONENT)
// ============================================================================
const firebaseConfig =
  typeof __firebase_config !== 'undefined'
    ? JSON.parse(__firebase_config)
    : {
        apiKey: 'demo-key',
        authDomain: 'demo.firebaseapp.com',
        projectId: 'demo-project',
      };

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'jitendhar-portfolio-2026';

// ============================================================================
// DEFAULT SEED DATA (USED IF FIRESTORE IS EMPTY)
// ============================================================================
const DEFAULT_PROFILE = {
  name: 'JITENDHAR',
  year: '2026',
  subtitle: 'VIDEO EDITOR',
  about:
    "Hi, I'm Jitendhar. I'm a passionate mobile video editor who creates cinematic edits, engaging reels, smooth transitions and creative motion graphics.",
  profileImage: '',
  instagram: 'https://instagram.com',
  youtube: 'https://youtube.com',
  whatsapp: 'https://wa.me/919999999999',
  email: 'jitendhar.edits@gmail.com',
  adminPassword: 'jitendhar2026',
};

const SOFTWARE_SKILLS = ['CapCut Mobile', 'Alight Motion'];
const EDITING_SKILLS = [
  'Cinematic Editing',
  'Velocity Editing',
  'Color Grading',
  'Motion Graphics',
  'Beat Sync',
  'Transitions',
];

const DEFAULT_PROJECTS = [
  {
    title: 'NEON DRIFT VELOCITY',
    category: 'Velocity Editing',
    aspectRatio: 'vertical',
    thumbnail:
      'https://images.unsplash.com/photo-1511919884226-fd3cad34687c?auto=format&fit=crop&w=600&q=80',
    videoUrl: 'https://www.youtube.com/watch?v=aqz-KE-bpKQ',
    featured: true,
    published: true,
    order: 0,
  },
  {
    title: 'CYBERPUNK CITY REEL',
    category: 'Cinematic Editing',
    aspectRatio: 'horizontal',
    thumbnail:
      'https://images.unsplash.com/photo-1519501025264-65ba15a82390?auto=format&fit=crop&w=900&q=80',
    videoUrl: 'https://www.youtube.com/watch?v=aqz-KE-bpKQ',
    featured: true,
    published: true,
    order: 1,
  },
  {
    title: 'MIDNIGHT BEAT SYNC',
    category: 'Beat Sync',
    aspectRatio: 'vertical',
    thumbnail:
      'https://images.unsplash.com/photo-1492684223066-81342ee5ff30?auto=format&fit=crop&w=600&q=80',
    videoUrl: 'https://www.youtube.com/watch?v=aqz-KE-bpKQ',
    featured: true,
    published: true,
    order: 2,
  },
  {
    title: 'DARK GRADE SHOWREEL',
    category: 'Color Grading',
    aspectRatio: 'horizontal',
    thumbnail:
      'https://images.unsplash.com/photo-1536440136628-849c177e76a1?auto=format&fit=crop&w=900&q=80',
    videoUrl: 'https://www.youtube.com/watch?v=aqz-KE-bpKQ',
    featured: true,
    published: true,
    order: 3,
  },
  {
    title: 'MOTION TYPOGRAPHY',
    category: 'Motion Graphics',
    aspectRatio: 'vertical',
    thumbnail:
      'https://images.unsplash.com/photo-1550745165-9bc0b252726f?auto=format&fit=crop&w=600&q=80',
    videoUrl: 'https://www.youtube.com/watch?v=aqz-KE-bpKQ',
    featured: false,
    published: true,
    order: 4,
  },
];

// ============================================================================
// HELPER UTILITIES
// ============================================================================

/**
 * Compresses an uploaded image file to a clean JPEG Base64 data URL
 * so it persists reliably in Firestore without hitting the 1MB doc limit.
 */
function compressImageFile(file, maxWidth = 720, quality = 0.78) {
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onload = (event) => {
      const img = new Image();
      img.onload = () => {
        const canvas = document.createElement('canvas');
        let width = img.width;
        let height = img.height;
        if (width > maxWidth) {
          height = Math.round((height * maxWidth) / width);
          width = maxWidth;
        }
        canvas.width = width;
        canvas.height = height;
        const ctx = canvas.getContext('2d');
        ctx.drawImage(img, 0, 0, width, height);
        const dataUrl = canvas.toDataURL('image/jpeg', quality);
        resolve(dataUrl);
      };
      img.onerror = () => reject(new Error('Could not process image file.'));
      img.src = event.target.result;
    };
    reader.onerror = () => reject(new Error('Could not read file.'));
    reader.readAsDataURL(file);
  });
}

/**
 * Converts a YouTube URL into an embeddable URL.
 * Returns null if it's a direct video URL (e.g. .mp4).
 */
function getYouTubeEmbedUrl(url) {
  if (!url) return null;
  const regExp =
    /(?:youtube\.com\/(?:[^/]+\/.+\/|(?:v|e(?:mbed)?|shorts)\/|.*[?&]v=)|youtu\.be\/)([^"&?/\s]{11})/;
  const match = url.match(regExp);
  return match ? `https://www.youtube.com/embed/${match[1]}?autoplay=1&rel=0` : null;
}

// Decorative minimalist corner marks matching the editorial blueprint
function PanelCornerMarks() {
  return (
    <>
      <div className="pointer-events-none absolute top-4 left-4 flex items-center gap-1.5 opacity-60">
        <span className="inline-block h-2.5 w-2.5 border-t border-l border-white/80" />
        <span className="inline-block h-1 w-1 rounded-full bg-white/80" />
      </div>
      <div className="pointer-events-none absolute top-4 right-4 flex items-center gap-1.5 opacity-60">
        <span className="font-mono text-[9px] tracking-[0.25em] text-white/60">
          ED.26
        </span>
        <span className="inline-block h-2.5 w-2.5 border-t border-r border-white/80" />
      </div>
      <div className="pointer-events-none absolute bottom-4 left-4 flex items-center gap-1.5 opacity-60">
        <span className="inline-block h-2.5 w-2.5 border-b border-l border-white/80" />
        <span className="font-mono text-[9px] tracking-[0.25em] text-white/50">
          JITENDHAR
        </span>
      </div>
      <div className="pointer-events-none absolute bottom-4 right-4 flex items-center gap-1.5 opacity-60">
        <span className="inline-block h-1 w-1 bg-white/70" />
        <span className="inline-block h-2.5 w-2.5 border-b border-r border-white/80" />
      </div>
    </>
  );
}

// Fallback silhouette when no profile picture is uploaded
function ProfilePlaceholder({ className = '' }) {
  return (
    <div
      className={`flex flex-col items-center justify-center bg-gradient-to-b from-[#0b132b] to-[#05070c] text-white/40 ${className}`}
    >
      <User className="h-16 w-16 stroke-[1.2]" />
      <span className="mt-2 font-mono text-[10px] tracking-[0.2em] uppercase">
        No Photo
      </span>
    </div>
  );
}

// ============================================================================
// MAIN APPLICATION
// ============================================================================
export default function App() {
  // Firebase Auth state
  const [user, setUser] = useState(null);

  // Portfolio Data state
  const [profile, setProfile] = useState(DEFAULT_PROFILE);
  const [projects, setProjects] = useState([]);
  const [loadingData, setLoadingData] = useState(true);
  const seededRef = useRef(false);

  // UI & Navigation state
  const [activeVideo, setActiveVideo] = useState(null);
  const [showAdmin, setShowAdmin] = useState(false);
  const [isAdminUnlocked, setIsAdminUnlocked] = useState(false);
  const [passwordInput, setPasswordInput] = useState('');
  const [authError, setAuthError] = useState('');
  const [adminTab, setAdminTab] = useState('photo'); // 'photo' | 'bio' | 'projects'
  const [toast, setToast] = useState(null);

  // Admin: Bio Form state
  const [bioForm, setBioForm] = useState(DEFAULT_PROFILE);
  const [savingBio, setSavingBio] = useState(false);

  // Admin: Project Form state
  const [editingProjectId, setEditingProjectId] = useState(null);
  const [projectForm, setProjectForm] = useState({
    title: '',
    category: 'Cinematic Editing',
    aspectRatio: 'vertical',
    thumbnail: '',
    videoUrl: '',
    featured: false,
    published: true,
  });
  const [savingProject, setSavingProject] = useState(false);
  const [uploadingPhoto, setUploadingPhoto] = useState(false);

  // Helper toast notification (never uses alert/confirm)
  const showToast = (message, type = 'success') => {
    setToast({ message, type });
    setTimeout(() => setToast(null), 3200);
  };

  // --------------------------------------------------------------------------
  // 1. FIREBASE AUTHENTICATION (RUNS FIRST)
  // --------------------------------------------------------------------------
  useEffect(() => {
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (err) {
        console.error('Auth init error:', err);
      }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, (u) => {
      setUser(u);
    });
    return () => unsubscribe();
  }, []);

  // --------------------------------------------------------------------------
  // 2. FIRESTORE REAL-TIME SUBSCRIPTIONS (GUARDED WITH if (!user) return;)
  // --------------------------------------------------------------------------
  useEffect(() => {
    if (!user) return;

    const profileRef = doc(db, 'artifacts', appId, 'public', 'data', 'profile', 'main');
    const projectsRef = collection(db, 'artifacts', appId, 'public', 'data', 'projects');

    const unsubProfile = onSnapshot(
      profileRef,
      (snap) => {
        if (snap.exists()) {
          const data = { ...DEFAULT_PROFILE, ...snap.data() };
          setProfile(data);
          setBioForm(data);
        } else {
          // Seed initial profile document
          setDoc(profileRef, DEFAULT_PROFILE).catch((e) =>
            console.error('Seed profile error:', e)
          );
        }
      },
      (error) => {
        console.error('Profile listener error:', error);
      }
    );

    const unsubProjects = onSnapshot(
      projectsRef,
      (snap) => {
        if (snap.empty && !seededRef.current) {
          seededRef.current = true;
          DEFAULT_PROJECTS.forEach((proj) => {
            addDoc(projectsRef, proj).catch((e) =>
              console.error('Seed project error:', e)
            );
          });
        } else {
          const list = snap.docs
            .map((d) => ({ id: d.id, ...d.data() }))
            .sort((a, b) => (a.order ?? 0) - (b.order ?? 0));
          setProjects(list);
        }
        setLoadingData(false);
      },
      (error) => {
        console.error('Projects listener error:', error);
        setLoadingData(false);
      }
    );

    return () => {
      unsubProfile();
      unsubProjects();
    };
  }, [user]);

  // --------------------------------------------------------------------------
  // NAVIGATION HELPERS
  // --------------------------------------------------------------------------
  const scrollToSection = (id) => {
    const el = document.getElementById(id);
    if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
  };

  // --------------------------------------------------------------------------
  // ADMIN AUTH HANDLER
  // --------------------------------------------------------------------------
  const handleAdminUnlock = (e) => {
    e.preventDefault();
    const validPass = profile.adminPassword || 'jitendhar2026';
    if (passwordInput === validPass) {
      setIsAdminUnlocked(true);
      setAuthError('');
      setPasswordInput('');
      setBioForm(profile);
    } else {
      setAuthError('Incorrect password. Default is: jitendhar2026');
    }
  };

  // --------------------------------------------------------------------------
  // PROFILE PICTURE MANAGEMENT (SYNCED ACROSS ALL 3 PANELS)
  // --------------------------------------------------------------------------
  const handleProfilePhotoUpload = async (e) => {
    const file = e.target.files?.[0];
    if (!file || !user) return;
    setUploadingPhoto(true);
    try {
      const dataUrl = await compressImageFile(file, 720, 0.8);
      const profileRef = doc(db, 'artifacts', appId, 'public', 'data', 'profile', 'main');
      await setDoc(profileRef, { ...profile, profileImage: dataUrl }, { merge: true });
      showToast('Profile picture updated across all panels!');
    } catch (err) {
      console.error(err);
      showToast('Failed to upload image. Try a smaller file.', 'error');
    } finally {
      setUploadingPhoto(false);
      e.target.value = '';
    }
  };

  const handleRemoveProfilePhoto = async () => {
    if (!user) return;
    try {
      const profileRef = doc(db, 'artifacts', appId, 'public', 'data', 'profile', 'main');
      await setDoc(profileRef, { ...profile, profileImage: '' }, { merge: true });
      showToast('Profile picture removed.');
    } catch (err) {
      console.error(err);
      showToast('Error removing photo.', 'error');
    }
  };

  // --------------------------------------------------------------------------
  // BIO & CONTACT MANAGEMENT
  // --------------------------------------------------------------------------
  const handleSaveBio = async (e) => {
    e.preventDefault();
    if (!user) return;
    setSavingBio(true);
    try {
      const profileRef = doc(db, 'artifacts', appId, 'public', 'data', 'profile', 'main');
      await setDoc(profileRef, bioForm, { merge: true });
      showToast('Profile & contact details saved!');
    } catch (err) {
      console.error(err);
      showToast('Failed to save changes.', 'error');
    } finally {
      setSavingBio(false);
    }
  };

  // --------------------------------------------------------------------------
  // PROJECT MANAGEMENT (CRUD + REORDER + PUBLISH)
  // --------------------------------------------------------------------------
  const handleThumbnailUpload = async (e) => {
    const file = e.target.files?.[0];
    if (!file) return;
    try {
      const dataUrl = await compressImageFile(file, 640, 0.78);
      setProjectForm((prev) => ({ ...prev, thumbnail: dataUrl }));
      showToast('Thumbnail ready!');
    } catch (err) {
      showToast('Could not process thumbnail.', 'error');
    } finally {
      e.target.value = '';
    }
  };

  const handleSaveProject = async (e) => {
    e.preventDefault();
    if (!user || !projectForm.title.trim()) {
      showToast('Please enter a project title.', 'error');
      return;
    }
    setSavingProject(true);
    try {
      const projectsRef = collection(db, 'artifacts', appId, 'public', 'data', 'projects');
      if (editingProjectId) {
        const docRef = doc(db, 'artifacts', appId, 'public', 'data', 'projects', editingProjectId);
        await updateDoc(docRef, { ...projectForm });
        showToast('Project updated!');
      } else {
        await addDoc(projectsRef, {
          ...projectForm,
          order: projects.length,
        });
        showToast('New project added!');
      }
      setEditingProjectId(null);
      setProjectForm({
        title: '',
        category: 'Cinematic Editing',
        aspectRatio: 'vertical',
        thumbnail: '',
        videoUrl: '',
        featured: false,
        published: true,
      });
    } catch (err) {
      console.error(err);
      showToast('Failed to save project.', 'error');
    } finally {
      setSavingProject(false);
    }
  };

  const handleEditProject = (proj) => {
    setEditingProjectId(proj.id);
    setProjectForm({
      title: proj.title || '',
      category: proj.category || 'Cinematic Editing',
      aspectRatio: proj.aspectRatio || 'vertical',
      thumbnail: proj.thumbnail || '',
      videoUrl: proj.videoUrl || '',
      featured: Boolean(proj.featured),
      published: proj.published !== false,
    });
  };

  const handleDeleteProject = async (id) => {
    if (!user) return;
    try {
      await deleteDoc(doc(db, 'artifacts', appId, 'public', 'data', 'projects', id));
      showToast('Project deleted.');
    } catch (err) {
      showToast('Failed to delete project.', 'error');
    }
  };

  const handleTogglePublished = async (proj) => {
    if (!user) return;
    try {
      await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'projects', proj.id), {
        published: proj.published === false,
      });
    } catch (err) {
      showToast('Failed to update status.', 'error');
    }
  };

  const handleMoveProject = async (index, direction) => {
    const targetIndex = index + direction;
    if (targetIndex < 0 || targetIndex >= projects.length || !user) return;
    const current = projects[index];
    const target = projects[targetIndex];
    try {
      await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'projects', current.id), {
        order: targetIndex,
      });
      await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'projects', target.id), {
        order: index,
      });
    } catch (err) {
      showToast('Failed to reorder.', 'error');
    }
  };

  // Filtered public lists
  const publishedProjects = projects.filter((p) => p.published !== false);
  const featuredProjects = publishedProjects.filter((p) => p.featured).slice(0, 4);

  return (
    <div className="min-h-screen bg-[#05070c] text-white selection:bg-blue-600 selection:text-white">
      {/* Custom Google Fonts & Editorial Styles */}
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Anton&family=Barlow+Condensed:wght@500;600;700;800&family=Inter:wght@300;400;500;600&display=swap');

        html {
          scroll-behavior: smooth;
        }
        body {
          background-color: #05070c;
          font-family: 'Inter', sans-serif;
        }
        .font-display {
          font-family: 'Barlow Condensed', 'Anton', sans-serif;
        }
        .editorial-panel {
          background: radial-gradient(circle at 80% 15%, rgba(23, 55, 118, 0.32), rgba(7, 11, 22, 0.96) 62%, #05070c 100%);
          box-shadow: 0 0 65px rgba(29, 78, 216, 0.14), inset 0 1px 0 rgba(255, 255, 255, 0.08);
        }
        .blue-portrait-glow {
          box-shadow: 0 0 45px rgba(37, 99, 235, 0.38);
        }
      `}</style>

      {/* TOAST NOTIFICATION */}
      {toast && (
        <div
          className={`fixed bottom-5 right-5 z-[100] flex items-center gap-2 border px-4 py-3 text-xs tracking-wider uppercase shadow-2xl backdrop-blur-md transition-all ${
            toast.type === 'error'
              ? 'border-red-500/40 bg-red-950/90 text-red-100'
              : 'border-blue-500/40 bg-[#0b132b]/95 text-blue-100'
          }`}
        >
          {toast.type === 'error' ? (
            <AlertCircle className="h-4 w-4 text-red-400" />
          ) : (
            <Check className="h-4 w-4 text-blue-400" />
          )}
          {toast.message}
        </div>
      )}

      {/* SUBTLE TOP-RIGHT ADMIN TRIGGER */}
      <div className="fixed top-4 right-4 z-40">
        <button
          onClick={() => setShowAdmin(true)}
          className="flex items-center gap-2 border border-white/15 bg-[#05070c]/80 px-3.5 py-2 text-[10px] font-medium tracking-[0.22em] text-white/75 uppercase backdrop-blur-md transition hover:border-blue-500/60 hover:text-white"
        >
          <Lock className="h-3 w-3 text-blue-400" />
          <span>Admin</span>
        </button>
      </div>

      {/* MAIN VERTICAL FOUR-PANEL CONTAINER */}
      <main className="mx-auto flex w-full max-w-5xl flex-col gap-10 px-4 py-8 sm:gap-14 sm:px-6 sm:py-12">
        {/* ==================================================================
            PANEL 1 – INTRODUCTION
        ================================================================== */}
        <section
          id="section-1"
          className="editorial-panel relative flex min-h-[540px] flex-col justify-center overflow-hidden border border-blue-500/20 px-6 py-16 sm:min-h-[600px] sm:px-14 sm:py-20"
        >
          <PanelCornerMarks />

          <div className="relative z-10 grid grid-cols-1 items-center gap-10 md:grid-cols-12 md:gap-12">
            {/* Left Side: Profile Picture inside vibrant RED geometric frame */}
            <div className="flex justify-center md:col-span-5 md:justify-start">
              <div className="relative w-60 sm:w-72">
                {/* Offset red geometric background frame */}
                <div className="absolute -top-4 -left-4 h-full w-full bg-[#dc2626] shadow-[0_0_40px_rgba(220,38,38,0.35)]" />
                <div className="relative aspect-[3/4] w-full overflow-hidden border border-white/20 bg-[#0b101d]">
                  {profile.profileImage ? (
                    <img
                      src={profile.profileImage}
                      alt={profile.name}
                      className="h-full w-full object-cover object-top"
                    />
                  ) : (
                    <ProfilePlaceholder className="h-full w-full" />
                  )}
                  <div className="pointer-events-none absolute inset-0 bg-gradient-to-t from-black/40 via-transparent to-transparent" />
                </div>
              </div>
            </div>

            {/* Right Side: Condensed Bold Typography & Minimal Nav */}
            <div className="flex flex-col items-center text-center md:col-span-7 md:items-start md:text-left">
              <p className="font-mono text-[11px] tracking-[0.38em] text-blue-300/80 uppercase">
                {profile.name}
              </p>

              <h1 className="font-display mt-1 text-7xl leading-[0.88] font-extrabold tracking-tight text-white uppercase sm:text-8xl lg:text-9xl">
                PORTFOLIO
              </h1>

              <div className="mt-4 flex items-center gap-4 border-y border-white/15 py-2.5">
                <span className="font-display text-3xl font-bold tracking-wider text-white sm:text-4xl">
                  {profile.year || '2026'}
                </span>
                <span className="h-6 w-px bg-white/25" />
                <span className="font-mono text-xs tracking-[0.32em] text-slate-300 uppercase sm:text-sm">
                  {profile.subtitle || 'VIDEO EDITOR'}
                </span>
              </div>

              {/* Minimalist spaced navigation links */}
              <nav className="mt-10 flex flex-wrap items-center justify-center gap-6 sm:gap-9 md:justify-start">
                <button
                  onClick={() => scrollToSection('section-2')}
                  className="group relative pb-1 font-mono text-xs tracking-[0.28em] text-white uppercase transition hover:text-blue-300"
                >
                  START
                  <span className="absolute bottom-0 left-0 h-px w-full bg-red-500 transition-all group-hover:bg-blue-400" />
                </button>
                <button
                  onClick={() => setShowAdmin(true)}
                  className="font-mono text-xs tracking-[0.28em] text-slate-400 uppercase transition hover:text-white"
                >
                  OPTIONS
                </button>
                <button
                  onClick={() => scrollToSection('section-4')}
                  className="font-mono text-xs tracking-[0.28em] text-slate-400 uppercase transition hover:text-white"
                >
                  CONTACT
                </button>
              </nav>
            </div>
          </div>
        </section>

        {/* ==================================================================
            PANEL 2 – PROFILE
        ================================================================== */}
        <section
          id="section-2"
          className="editorial-panel relative overflow-hidden border border-blue-500/20 px-6 py-16 sm:px-14 sm:py-20"
        >
          <PanelCornerMarks />

          <div className="relative z-10 grid grid-cols-1 items-center gap-10 md:grid-cols-12 md:gap-12">
            {/* Left Column: HELLO, I AM / JITENDHAR + Blue-lit portrait */}
            <div className="md:col-span-5">
              <p className="font-mono text-[11px] tracking-[0.32em] text-blue-300/80 uppercase">
                HELLO, I AM
              </p>
              <h2 className="font-display mt-1 text-6xl leading-none font-extrabold tracking-tight text-white uppercase sm:text-7xl">
                {profile.name}
              </h2>

              <div className="blue-portrait-glow relative mt-6 aspect-[3/4] w-full max-w-xs overflow-hidden border border-blue-500/30 bg-[#081020]">
                {profile.profileImage ? (
                  <img
                    src={profile.profileImage}
                    alt={profile.name}
                    className="h-full w-full object-cover object-top"
                  />
                ) : (
                  <ProfilePlaceholder className="h-full w-full" />
                )}
                {/* Cinematic blue lighting overlay */}
                <div className="pointer-events-none absolute inset-0 bg-gradient-to-tr from-blue-900/50 via-transparent to-cyan-400/15 mix-blend-screen" />
                <div className="pointer-events-none absolute inset-0 ring-1 ring-inset ring-blue-400/25" />
              </div>
            </div>

            {/* Right Column: About Me + Software Skills + Editing Skills */}
            <div className="flex flex-col gap-8 md:col-span-7">
              <div>
                <h3 className="font-display border-b border-white/15 pb-2 text-2xl font-bold tracking-[0.12em] text-white uppercase">
                  ABOUT ME
                </h3>
                <p className="mt-4 max-w-xl text-sm leading-relaxed text-slate-300 sm:text-base">
                  {profile.about}
                </p>
              </div>

              <div>
                <h4 className="font-mono text-[11px] font-semibold tracking-[0.28em] text-blue-300 uppercase">
                  SOFTWARE SKILLS
                </h4>
                <div className="mt-3 flex flex-wrap gap-3">
                  {SOFTWARE_SKILLS.map((skill) => (
                    <span
                      key={skill}
                      className="border border-blue-400/30 bg-blue-950/40 px-4 py-2 font-mono text-xs tracking-wider text-white uppercase"
                    >
                      {skill}
                    </span>
                  ))}
                </div>
              </div>

              <div>
                <h4 className="font-mono text-[11px] font-semibold tracking-[0.28em] text-blue-300 uppercase">
                  EDITING SKILLS
                </h4>
                <div className="mt-3 grid grid-cols-2 gap-2.5 sm:grid-cols-3">
                  {EDITING_SKILLS.map((skill) => (
                    <div
                      key={skill}
                      className="flex items-center gap-2 border border-white/10 bg-white/[0.03] px-3 py-2 text-xs text-slate-200"
                    >
                      <span className="h-1.5 w-1.5 rounded-full bg-blue-400" />
                      <span>{skill}</span>
                    </div>
                  ))}
                </div>
              </div>
            </div>
          </div>
        </section>

        {/* ==================================================================
            PANEL 3 – RECAP PROJECT 2026
        ================================================================== */}
        <section
          id="section-3"
          className="editorial-panel relative overflow-hidden border border-blue-500/20 px-6 py-16 sm:px-14 sm:py-20"
        >
          <PanelCornerMarks />

          <div className="relative z-10">
            <div className="flex flex-col justify-between gap-3 border-b border-white/15 pb-5 sm:flex-row sm:items-end">
              <div>
                <p className="font-mono text-[11px] tracking-[0.32em] text-blue-300/80 uppercase">
                  SELECTED WORKS
                </p>
                <h2 className="font-display mt-1 text-5xl leading-none font-extrabold tracking-tight text-white uppercase sm:text-6xl">
                  RECAP PROJECT {profile.year || '2026'}
                </h2>
              </div>
              <span className="font-mono text-[11px] tracking-[0.2em] text-slate-400 uppercase">
                {publishedProjects.length} EDITS
              </span>
            </div>

            {loadingData ? (
              <div className="py-20 text-center font-mono text-xs tracking-widest text-slate-400 uppercase">
                Loading Projects...
              </div>
            ) : publishedProjects.length === 0 ? (
              <div className="py-20 text-center font-mono text-xs tracking-widest text-slate-400 uppercase">
                No published projects yet. Add videos from the Admin Dashboard.
              </div>
            ) : (
              <div className="mt-10 grid grid-cols-1 gap-5 sm:grid-cols-2 lg:grid-cols-3">
                {publishedProjects.map((project, idx) => {
                  const isHorizontal = project.aspectRatio === 'horizontal';
                  return (
                    <button
                      key={project.id || idx}
                      onClick={() => setActiveVideo(project)}
                      className={`group relative overflow-hidden border border-white/10 bg-[#080d1a] text-left transition duration-300 hover:border-blue-400/60 hover:shadow-[0_0_30px_rgba(37,99,235,0.28)] ${
                        isHorizontal ? 'lg:col-span-2 aspect-video' : 'aspect-[4/5]'
                      }`}
                    >
                      {project.thumbnail ? (
                        <img
                          src={project.thumbnail}
                          alt={project.title}
                          className="h-full w-full object-cover transition duration-500 group-hover:scale-105"
                        />
                      ) : (
                        <div className="flex h-full w-full items-center justify-center bg-[#0b132b] text-slate-500">
                          <Film className="h-10 w-10" />
                        </div>
                      )}

                      {/* Dark gradient overlay */}
                      <div className="absolute inset-0 bg-gradient-to-t from-black/90 via-black/25 to-transparent" />

                      {/* Center Play Button */}
                      <div className="absolute inset-0 flex items-center justify-center">
                        <span className="flex h-12 w-12 items-center justify-center rounded-full border border-white/40 bg-black/50 text-white backdrop-blur-sm transition duration-300 group-hover:scale-110 group-hover:border-blue-400 group-hover:bg-blue-600/80">
                          <Play className="ml-0.5 h-5 w-5 fill-current" />
                        </span>
                      </div>

                      {/* Card Footer */}
                      <div className="absolute right-0 bottom-0 left-0 p-4">
                        <span className="inline-block border border-blue-400/30 bg-blue-950/70 px-2 py-0.5 font-mono text-[10px] tracking-[0.18em] text-blue-200 uppercase backdrop-blur-sm">
                          {project.category}
                        </span>
                        <h3 className="font-display mt-1.5 text-xl font-bold tracking-wide text-white uppercase sm:text-2xl">
                          {project.title}
                        </h3>
                      </div>
                    </button>
                  );
                })}
              </div>
            )}
          </div>
        </section>

        {/* ==================================================================
            PANEL 4 – CONTACT & THANK YOU
        ================================================================== */}
        <section
          id="section-4"
          className="editorial-panel relative overflow-hidden border border-blue-500/20 px-6 py-16 sm:px-14 sm:py-20"
        >
          <PanelCornerMarks />

          <div className="relative z-10 flex flex-col gap-12">
            <div className="grid grid-cols-1 items-center gap-10 md:grid-cols-12">
              {/* Left Side: Circular Profile Pic + Contact Me Links */}
              <div className="flex flex-col items-start md:col-span-6">
                <div className="flex items-center gap-5">
                  <div className="h-20 w-20 overflow-hidden rounded-full border-2 border-blue-400/60 bg-[#0b132b] shadow-[0_0_25px_rgba(37,99,235,0.4)]">
                    {profile.profileImage ? (
                      <img
                        src={profile.profileImage}
                        alt={profile.name}
                        className="h-full w-full object-cover object-top"
                      />
                    ) : (
                      <ProfilePlaceholder className="h-full w-full" />
                    )}
                  </div>
                  <div>
                    <h3 className="font-display text-4xl font-extrabold tracking-wide text-white uppercase">
                      CONTACT ME
                    </h3>
                    <p className="font-mono text-[10px] tracking-[0.25em] text-blue-300/80 uppercase">
                      LET&apos;S CREATE TOGETHER
                    </p>
                  </div>
                </div>

                <div className="mt-7 flex w-full max-w-sm flex-col gap-2.5">
                  <a
                    href={profile.instagram}
                    target="_blank"
                    rel="noreferrer"
                    className="flex items-center justify-between border border-white/10 bg-white/[0.03] px-4 py-3 text-xs tracking-wider text-slate-200 transition hover:border-blue-400/50 hover:bg-blue-950/30 hover:text-white"
                  >
                    <span className="flex items-center gap-3">
                      <Instagram className="h-4 w-4 text-pink-400" />
                      INSTAGRAM
                    </span>
                    <ExternalLink className="h-3.5 w-3.5 opacity-50" />
                  </a>
                  <a
                    href={profile.youtube}
                    target="_blank"
                    rel="noreferrer"
                    className="flex items-center justify-between border border-white/10 bg-white/[0.03] px-4 py-3 text-xs tracking-wider text-slate-200 transition hover:border-blue-400/50 hover:bg-blue-950/30 hover:text-white"
                  >
                    <span className="flex items-center gap-3">
                      <Youtube className="h-4 w-4 text-red-500" />
                      YOUTUBE
                    </span>
                    <ExternalLink className="h-3.5 w-3.5 opacity-50" />
                  </a>
                  <a
                    href={profile.whatsapp}
                    target="_blank"
                    rel="noreferrer"
                    className="flex items-center justify-between border border-white/10 bg-white/[0.03] px-4 py-3 text-xs tracking-wider text-slate-200 transition hover:border-blue-400/50 hover:bg-blue-950/30 hover:text-white"
                  >
                    <span className="flex items-center gap-3">
                      <MessageCircle className="h-4 w-4 text-emerald-400" />
                      WHATSAPP
                    </span>
                    <ExternalLink className="h-3.5 w-3.5 opacity-50" />
                  </a>
                  <a
                    href={`mailto:${profile.email}`}
                    className="flex items-center justify-between border border-white/10 bg-white/[0.03] px-4 py-3 text-xs tracking-wider text-slate-200 transition hover:border-blue-400/50 hover:bg-blue-950/30 hover:text-white"
                  >
                    <span className="flex items-center gap-3 truncate">
                      <Mail className="h-4 w-4 shrink-0 text-blue-400" />
                      <span className="truncate">{profile.email}</span>
                    </span>
                    <ExternalLink className="h-3.5 w-3.5 shrink-0 opacity-50" />
                  </a>
                </div>
              </div>

              {/* Right Side: Giant THANK YOU 2026 */}
              <div className="flex flex-col items-start md:col-span-6 md:items-end md:text-right">
                <h2 className="font-display text-7xl leading-[0.86] font-extrabold tracking-tight text-white uppercase sm:text-8xl lg:text-9xl">
                  THANK
                  <br />
                  YOU
                </h2>
                <span className="font-display mt-3 text-4xl font-bold tracking-[0.2em] text-blue-400">
                  {profile.year || '2026'}
                </span>
              </div>
            </div>

            {/* Bottom Strip: Featured Project Thumbnails */}
            {featuredProjects.length > 0 && (
              <div className="border-t border-white/15 pt-6">
                <p className="mb-3 font-mono text-[10px] tracking-[0.3em] text-slate-400 uppercase">
                  FEATURED RECAP
                </p>
                <div className="grid grid-cols-2 gap-3 sm:grid-cols-4">
                  {featuredProjects.map((proj) => (
                    <button
                      key={proj.id}
                      onClick={() => setActiveVideo(proj)}
                      className="group relative aspect-video overflow-hidden border border-white/10 bg-[#080d1a] transition hover:border-blue-400/60"
                    >
                      <img
                        src={proj.thumbnail}
                        alt={proj.title}
                        className="h-full w-full object-cover transition duration-300 group-hover:scale-110"
                      />
                      <div className="absolute inset-0 flex items-center justify-center bg-black/40 opacity-0 transition group-hover:opacity-100">
                        <Play className="h-5 w-5 fill-white text-white" />
                      </div>
                    </button>
                  ))}
                </div>
              </div>
            )}
          </div>
        </section>
      </main>

      {/* ====================================================================
          MODAL: VIDEO PLAYER
      ==================================================================== */}
      {activeVideo && (
        <div
          className="fixed inset-0 z-50 flex items-center justify-center bg-black/90 p-4 backdrop-blur-md"
          onClick={() => setActiveVideo(null)}
        >
          <div
            className={`relative w-full overflow-hidden border border-blue-500/30 bg-[#05070c] shadow-2xl ${
              activeVideo.aspectRatio === 'vertical' ? 'max-w-sm' : 'max-w-4xl'
            }`}
            onClick={(e) => e.stopPropagation()}
          >
            <div className="flex items-center justify-between border-b border-white/10 px-4 py-3">
              <div>
                <p className="font-mono text-[10px] tracking-[0.2em] text-blue-300 uppercase">
                  {activeVideo.category}
                </p>
                <h3 className="font-display text-xl font-bold tracking-wide text-white uppercase">
                  {activeVideo.title}
                </h3>
              </div>
              <button
                onClick={() => setActiveVideo(null)}
                className="border border-white/15 p-1.5 text-slate-300 transition hover:border-white hover:text-white"
              >
                <X className="h-4 w-4" />
              </button>
            </div>

            <div
              className={`w-full bg-black ${
                activeVideo.aspectRatio === 'vertical' ? 'aspect-[9/16]' : 'aspect-video'
              }`}
            >
              {getYouTubeEmbedUrl(activeVideo.videoUrl) ? (
                <iframe
                  src={getYouTubeEmbedUrl(activeVideo.videoUrl)}
                  title={activeVideo.title}
                  className="h-full w-full"
                  allow="autoplay; encrypted-media; picture-in-picture"
                  allowFullScreen
                />
              ) : activeVideo.videoUrl ? (
                <video
                  src={activeVideo.videoUrl}
                  controls
                  autoPlay
                  className="h-full w-full object-contain"
                />
              ) : (
                <div className="flex h-full w-full flex-col items-center justify-center p-6 text-center text-slate-400">
                  <Film className="mb-2 h-10 w-10 opacity-40" />
                  <p className="text-xs">No video URL provided for this project.</p>
                </div>
              )}
            </div>
          </div>
        </div>
      )}

      {/* ====================================================================
          MODAL: PASSWORD-PROTECTED ADMIN DASHBOARD
      ==================================================================== */}
      {showAdmin && (
        <div className="fixed inset-0 z-50 flex items-center justify-center bg-black/85 p-3 backdrop-blur-md sm:p-6">
          <div className="relative flex max-h-[92vh] w-full max-w-4xl flex-col overflow-hidden border border-blue-500/30 bg-[#070b16] shadow-2xl">
            {/* Admin Header */}
            <div className="flex items-center justify-between border-b border-white/10 bg-[#05070c] px-5 py-4">
              <div className="flex items-center gap-2.5">
                {isAdminUnlocked ? (
                  <Unlock className="h-4 w-4 text-emerald-400" />
                ) : (
                  <Lock className="h-4 w-4 text-blue-400" />
                )}
                <h2 className="font-display text-2xl font-bold tracking-wider text-white uppercase">
                  ADMIN DASHBOARD
                </h2>
              </div>
              <div className="flex items-center gap-2">
                {isAdminUnlocked && (
                  <button
                    onClick={() => setIsAdminUnlocked(false)}
                    className="flex items-center gap-1.5 border border-white/15 px-3 py-1.5 font-mono text-[10px] tracking-widest text-slate-300 uppercase hover:border-red-400/50 hover:text-red-300"
                  >
                    <LogOut className="h-3 w-3" /> Lock
                  </button>
                )}
                <button
                  onClick={() => setShowAdmin(false)}
                  className="border border-white/15 p-1.5 text-slate-300 hover:border-white hover:text-white"
                >
                  <X className="h-4 w-4" />
                </button>
              </div>
            </div>

            {!isAdminUnlocked ? (
              /* Password Gate */
              <form
                onSubmit={handleAdminUnlock}
                className="flex flex-col items-center justify-center px-6 py-16 text-center"
              >
                <div className="mb-4 flex h-14 w-14 items-center justify-center rounded-full border border-blue-500/40 bg-blue-950/50 text-blue-300">
                  <Lock className="h-6 w-6" />
                </div>
                <h3 className="font-display text-3xl font-bold tracking-wide text-white uppercase">
                  ENTER ADMIN PASSWORD
                </h3>
                <p className="mt-1 text-xs text-slate-400">
                  Protected management panel for profile photo, bio &amp; projects.
                </p>

                <input
                  type="password"
                  value={passwordInput}
                  onChange={(e) => setPasswordInput(e.target.value)}
                  placeholder="Enter password"
                  className="mt-6 w-full max-w-xs border border-white/20 bg-[#05070c] px-4 py-3 text-center text-sm text-white outline-none focus:border-blue-500"
                />
                {authError && (
                  <p className="mt-2 text-xs text-red-400">{authError}</p>
                )}
                <button
                  type="submit"
                  className="mt-5 w-full max-w-xs bg-blue-600 py-3 font-mono text-xs font-semibold tracking-[0.25em] text-white uppercase transition hover:bg-blue-500"
                >
                  UNLOCK
                </button>
                <p className="mt-4 font-mono text-[10px] text-slate-500">
                  Default password: jitendhar2026
                </p>
              </form>
            ) : (
              /* Unlocked Dashboard */
              <div className="flex flex-1 flex-col overflow-hidden">
                {/* Tabs */}
                <div className="flex border-b border-white/10 bg-[#05070c]/60">
                  {[
                    { id: 'photo', label: 'Profile Photo', icon: ImageIcon },
                    { id: 'bio', label: 'Bio & Contact', icon: Settings },
                    { id: 'projects', label: 'Projects', icon: Film },
                  ].map((tab) => (
                    <button
                      key={tab.id}
                      onClick={() => setAdminTab(tab.id)}
                      className={`flex flex-1 items-center justify-center gap-2 border-b-2 py-3.5 font-mono text-[11px] tracking-[0.18em] uppercase transition ${
                        adminTab === tab.id
                          ? 'border-blue-500 bg-blue-950/25 text-white'
                          : 'border-transparent text-slate-400 hover:text-white'
                      }`}
                    >
                      <tab.icon className="h-3.5 w-3.5" />
                      <span className="hidden sm:inline">{tab.label}</span>
                    </button>
                  ))}
                </div>

                {/* Tab Body */}
                <div className="flex-1 overflow-y-auto p-5 sm:p-6">
                  {/* TAB 1: PROFILE PHOTO */}
                  {adminTab === 'photo' && (
                    <div className="flex flex-col items-center gap-6 sm:flex-row sm:items-start">
                      <div className="relative h-64 w-52 shrink-0 overflow-hidden border border-blue-500/40 bg-[#05070c]">
                        {profile.profileImage ? (
                          <img
                            src={profile.profileImage}
                            alt="Current Profile"
                            className="h-full w-full object-cover object-top"
                          />
                        ) : (
                          <ProfilePlaceholder className="h-full w-full" />
                        )}
                      </div>

                      <div className="flex flex-1 flex-col gap-4">
                        <div>
                          <h3 className="font-display text-2xl font-bold tracking-wide text-white uppercase">
                            GLOBAL PROFILE PICTURE
                          </h3>
                          <p className="mt-1 text-xs leading-relaxed text-slate-400">
                            Uploading a new image automatically replaces your picture in{' '}
                            <strong className="text-white">Section 1</strong> (Red frame),{' '}
                            <strong className="text-white">Section 2</strong> (Blue-lit
                            portrait), and{' '}
                            <strong className="text-white">Section 4</strong> (Circular
                            avatar). Stored persistently in the cloud.
                          </p>
                        </div>

                        <div className="flex flex-wrap gap-3">
                          <label className="flex cursor-pointer items-center gap-2 bg-blue-600 px-5 py-3 font-mono text-xs font-semibold tracking-wider text-white uppercase transition hover:bg-blue-500">
                            <Upload className="h-4 w-4" />
                            {uploadingPhoto ? 'Uploading...' : 'Upload New Photo'}
                            <input
                              type="file"
                              accept="image/*"
                              onChange={handleProfilePhotoUpload}
                              disabled={uploadingPhoto}
                              className="hidden"
                            />
                          </label>

                          {profile.profileImage && (
                            <button
                              onClick={handleRemoveProfilePhoto}
                              className="flex items-center gap-2 border border-red-500/40 bg-red-950/30 px-4 py-3 font-mono text-xs tracking-wider text-red-300 uppercase transition hover:bg-red-900/50"
                            >
                              <Trash2 className="h-4 w-4" />
                              Remove Photo
                            </button>
                          )}
                        </div>
                      </div>
                    </div>
                  )}

                  {/* TAB 2: BIO & CONTACT */}
                  {adminTab === 'bio' && (
                    <form onSubmit={handleSaveBio} className="grid grid-cols-1 gap-4 sm:grid-cols-2">
                      <div>
                        <label className="mb-1 block font-mono text-[10px] tracking-widest text-slate-400 uppercase">
                          Display Name
                        </label>
                        <input
                          type="text"
                          value={bioForm.name || ''}
                          onChange={(e) => setBioForm({ ...bioForm, name: e.target.value })}
                          className="w-full border border-white/15 bg-[#05070c] px-3 py-2.5 text-sm text-white outline-none focus:border-blue-500"
                        />
                      </div>
                      <div className="grid grid-cols-2 gap-3">
                        <div>
                          <label className="mb-1 block font-mono text-[10px] tracking-widest text-slate-400 uppercase">
                            Year
                          </label>
                          <input
                            type="text"
                            value={bioForm.year || ''}
                            onChange={(e) => setBioForm({ ...bioForm, year: e.target.value })}
                            className="w-full border border-white/15 bg-[#05070c] px-3 py-2.5 text-sm text-white outline-none focus:border-blue-500"
                          />
                        </div>
                        <div>
                          <label className="mb-1 block font-mono text-[10px] tracking-widest text-slate-400 uppercase">
                            Subtitle
                          </label>
                          <input
                            type="text"
                            value={bioForm.subtitle || ''}
                            onChange={(e) => setBioForm({ ...bioForm, subtitle: e.target.value })}
                            className="w-full border border-white/15 bg-[#05070c] px-3 py-2.5 text-sm text-white outline-none focus:border-blue-500"
                          />
                        </div>
                      </div>

                      <div className="sm:col-span-2">
                        <label className="mb-1 block font-mono text-[10px] tracking-widest text-slate-400 uppercase">
                          About Me Introduction
                        </label>
                        <textarea
                          rows={3}
                          value={bioForm.about || ''}
                          onChange={(e) => setBioForm({ ...bioForm, about: e.target.value })}
                          className="w-full border border-white/15 bg-[#05070c] px-3 py-2.5 text-sm text-white outline-none focus:border-blue-500"
                        />
                      </div>

                      <div>
                        <label className="mb-1 block font-mono text-[10px] tracking-widest text-slate-400 uppercase">
                          Instagram URL
                        </label>
                        <input
                          type="url"
                          value={bioForm.instagram || ''}
                          onChange={(e) => setBioForm({ ...bioForm, instagram: e.target.value })}
                          className="w-full border border-white/15 bg-[#05070c] px-3 py-2.5 text-sm text-white outline-none focus:border-blue-500"
                        />
                      </div>
                      <div>
                        <label className="mb-1 block font-mono text-[10px] tracking-widest text-slate-400 uppercase">
                          YouTube URL
                        </label>
                        <input
                          type="url"
                          value={bioForm.youtube || ''}
                          onChange={(e) => setBioForm({ ...bioForm, youtube: e.target.value })}
                          className="w-full border border-white/15 bg-[#05070c] px-3 py-2.5 text-sm text-white outline-none focus:border-blue-500"
                        />
                      </div>
                      <div>
                        <label className="mb-1 block font-mono text-[10px] tracking-widest text-slate-400 uppercase">
                          WhatsApp URL
                        </label>
                        <input
                          type="url"
                          value={bioForm.whatsapp || ''}
                          onChange={(e) => setBioForm({ ...bioForm, whatsapp: e.target.value })}
                          className="w-full border border-white/15 bg-[#05070c] px-3 py-2.5 text-sm text-white outline-none focus:border-blue-500"
                        />
                      </div>
                      <div>
                        <label className="mb-1 block font-mono text-[10px] tracking-widest text-slate-400 uppercase">
                          Email Address
                        </label>
                        <input
                          type="email"
                          value={bioForm.email || ''}
                          onChange={(e) => setBioForm({ ...bioForm, email: e.target.value })}
                          className="w-full border border-white/15 bg-[#05070c] px-3 py-2.5 text-sm text-white outline-none focus:border-blue-500"
                        />
                      </div>
                      <div className="sm:col-span-2">
                        <label className="mb-1 block font-mono text-[10px] tracking-widest text-slate-400 uppercase">
                          Admin Password
                        </label>
                        <input
                          type="text"
                          value={bioForm.adminPassword || ''}
                          onChange={(e) => setBioForm({ ...bioForm, adminPassword: e.target.value })}
                          className="w-full border border-white/15 bg-[#05070c] px-3 py-2.5 text-sm text-white outline-none focus:border-blue-500"
                        />
                      </div>

                      <div className="sm:col-span-2">
                        <button
                          type="submit"
                          disabled={savingBio}
                          className="w-full bg-blue-600 py-3 font-mono text-xs font-semibold tracking-[0.22em] text-white uppercase transition hover:bg-blue-500 sm:w-auto sm:px-8"
                        >
                          {savingBio ? 'Saving...' : 'Save Changes'}
                        </button>
                      </div>
                    </form>
                  )}

                  {/* TAB 3: PROJECTS */}
                  {adminTab === 'projects' && (
                    <div className="flex flex-col gap-6">
                      {/* Add / Edit Form */}
                      <form
                        onSubmit={handleSaveProject}
                        className="grid grid-cols-1 gap-3 border border-white/10 bg-[#05070c] p-4 sm:grid-cols-2"
                      >
                        <div className="flex items-center justify-between sm:col-span-2">
                          <h3 className="font-display text-xl font-bold tracking-wide text-white uppercase">
                            {editingProjectId ? 'EDIT PROJECT' : 'ADD NEW PROJECT'}
                          </h3>
                          {editingProjectId && (
                            <button
                              type="button"
                              onClick={() => {
                                setEditingProjectId(null);
                                setProjectForm({
                                  title: '',
                                  category: 'Cinematic Editing',
                                  aspectRatio: 'vertical',
                                  thumbnail: '',
                                  videoUrl: '',
                                  featured: false,
                                  published: true,
                                });
                              }}
                              className="font-mono text-[10px] text-slate-400 underline hover:text-white"
                            >
                              Cancel Edit
                            </button>
                          )}
                        </div>

                        <input
                          type="text"
                          placeholder="Project Title"
                          value={projectForm.title}
                          onChange={(e) =>
                            setProjectForm({ ...projectForm, title: e.target.value })
                          }
                          className="border border-white/15 bg-[#070b16] px-3 py-2 text-sm text-white outline-none focus:border-blue-500"
                        />

                        <select
                          value={projectForm.category}
                          onChange={(e) =>
                            setProjectForm({ ...projectForm, category: e.target.value })
                          }
                          className="border border-white/15 bg-[#070b16] px-3 py-2 text-sm text-white outline-none focus:border-blue-500"
                        >
                          {EDITING_SKILLS.map((s) => (
                            <option key={s} value={s}>
                              {s}
                            </option>
                          ))}
                        </select>

                        <select
                          value={projectForm.aspectRatio}
                          onChange={(e) =>
                            setProjectForm({ ...projectForm, aspectRatio: e.target.value })
                          }
                          className="border border-white/15 bg-[#070b16] px-3 py-2 text-sm text-white outline-none focus:border-blue-500"
                        >
                          <option value="vertical">Vertical (9:16 Reel)</option>
                          <option value="horizontal">Horizontal (16:9)</option>
                        </select>

                        <input
                          type="url"
                          placeholder="Video URL (YouTube or MP4 link)"
                          value={projectForm.videoUrl}
                          onChange={(e) =>
                            setProjectForm({ ...projectForm, videoUrl: e.target.value })
                          }
                          className="border border-white/15 bg-[#070b16] px-3 py-2 text-sm text-white outline-none focus:border-blue-500"
                        />

                        <div className="flex items-center gap-2 sm:col-span-2">
                          <input
                            type="text"
                            placeholder="Thumbnail URL or upload image →"
                            value={projectForm.thumbnail}
                            onChange={(e) =>
                              setProjectForm({ ...projectForm, thumbnail: e.target.value })
                            }
                            className="flex-1 border border-white/15 bg-[#070b16] px-3 py-2 text-sm text-white outline-none focus:border-blue-500"
                          />
                          <label className="flex shrink-0 cursor-pointer items-center gap-1.5 border border-blue-500/40 bg-blue-950/50 px-3 py-2 font-mono text-[10px] tracking-wider text-blue-200 uppercase hover:bg-blue-900/60">
                            <Upload className="h-3.5 w-3.5" /> Upload
                            <input
                              type="file"
                              accept="image/*"
                              onChange={handleThumbnailUpload}
                              className="hidden"
                            />
                          </label>
                        </div>

                        <div className="flex flex-wrap items-center gap-5 pt-1 sm:col-span-2">
                          <label className="flex cursor-pointer items-center gap-2 text-xs text-slate-300">
                            <input
                              type="checkbox"
                              checked={projectForm.featured}
                              onChange={(e) =>
                                setProjectForm({ ...projectForm, featured: e.target.checked })
                              }
                            />
                            Featured on Contact Panel
                          </label>
                          <label className="flex cursor-pointer items-center gap-2 text-xs text-slate-300">
                            <input
                              type="checkbox"
                              checked={projectForm.published}
                              onChange={(e) =>
                                setProjectForm({ ...projectForm, published: e.target.checked })
                              }
                            />
                            Published (Visible publicly)
                          </label>
                        </div>

                        <button
                          type="submit"
                          disabled={savingProject}
                          className="flex items-center justify-center gap-2 bg-blue-600 py-2.5 font-mono text-xs font-semibold tracking-widest text-white uppercase hover:bg-blue-500 sm:col-span-2"
                        >
                          <Plus className="h-4 w-4" />
                          {editingProjectId ? 'Update Project' : 'Add Project'}
                        </button>
                      </form>

                      {/* Existing Projects List */}
                      <div className="flex flex-col gap-2.5">
                        {projects.map((proj, idx) => (
                          <div
                            key={proj.id}
                            className="flex items-center gap-3 border border-white/10 bg-[#05070c] p-2.5"
                          >
                            <div className="h-14 w-20 shrink-0 overflow-hidden bg-[#0b132b]">
                              {proj.thumbnail && (
                                <img
                                  src={proj.thumbnail}
                                  alt={proj.title}
                                  className="h-full w-full object-cover"
                                />
                              )}
                            </div>

                            <div className="min-w-0 flex-1">
                              <div className="flex items-center gap-2">
                                <h4 className="truncate font-display text-lg font-bold tracking-wide text-white uppercase">
                                  {proj.title}
                                </h4>
                                {proj.featured && (
                                  <Star className="h-3.5 w-3.5 shrink-0 fill-amber-400 text-amber-400" />
                                )}
                              </div>
                              <p className="font-mono text-[10px] text-slate-400 uppercase">
                                {proj.category} · {proj.aspectRatio}
                              </p>
                            </div>

                            <div className="flex shrink-0 items-center gap-1">
                              <button
                                onClick={() => handleMoveProject(idx, -1)}
                                disabled={idx === 0}
                                title="Move Up"
                                className="border border-white/10 p-1.5 text-slate-300 hover:border-blue-400 disabled:opacity-25"
                              >
                                <ArrowUp className="h-3.5 w-3.5" />
                              </button>
                              <button
                                onClick={() => handleMoveProject(idx, 1)}
                                disabled={idx === projects.length - 1}
                                title="Move Down"
                                className="border border-white/10 p-1.5 text-slate-300 hover:border-blue-400 disabled:opacity-25"
                              >
                                <ArrowDown className="h-3.5 w-3.5" />
                              </button>
                              <button
                                onClick={() => handleTogglePublished(proj)}
                                title={proj.published !== false ? 'Unpublish' : 'Publish'}
                                className={`border p-1.5 ${
                                  proj.published !== false
                                    ? 'border-emerald-500/40 text-emerald-400'
                                    : 'border-white/10 text-slate-500'
                                }`}
                              >
                                {proj.published !== false ? (
                                  <Eye className="h-3.5 w-3.5" />
                                ) : (
                                  <EyeOff className="h-3.5 w-3.5" />
                                )}
                              </button>
                              <button
                                onClick={() => handleEditProject(proj)}
                                title="Edit"
                                className="border border-white/10 p-1.5 text-blue-300 hover:border-blue-400"
                              >
                                <Edit3 className="h-3.5 w-3.5" />
                              </button>
                              <button
                                onClick={() => handleDeleteProject(proj.id)}
                                title="Delete"
                                className="border border-white/10 p-1.5 text-red-400 hover:border-red-500"
                              >
                                <Trash2 className="h-3.5 w-3.5" />
                              </button>
                            </div>
                          </div>
                        ))}
                      </div>
                    </div>
                  )}
                </div>
              </div>
            )}
          </div>
        </div>
      )}
    </div>
  );
}
```
