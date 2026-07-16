# app-askep-komga
E-Asuhan Keperawatan Komunitas dan Keluarga
import React from 'react';
import { Routes, Route, Navigate } from 'react-router-dom';
import { useAuth } from './context/AuthContext';
import Layout from './components/Layout';
import ProtectedRoute from './components/ProtectedRoute';
import Login from './pages/Login';
import Dashboard from './pages/Dashboard';
import Keluarga from './pages/Keluarga';
import DetailKeluarga from './pages/DetailKeluarga';
import Asuhan from './pages/Asuhan';
import HomeVisit from './pages/HomeVisit';
import Laporan from './pages/Laporan';

function App() {
  const { user, loading } = useAuth();
  
  if (loading) return (
    <div className="min-h-screen flex items-center justify-center">
      <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-primary-600"></div>
    </div>
  );

  return (
    <Routes>
      <Route path="/login" element={!user ? <Login /> : <Navigate to="/" />} />
      <Route element={<ProtectedRoute><Layout /></ProtectedRoute>}>
        <Route path="/" element={<Dashboard />} />
        <Route path="/keluarga" element={<Keluarga />} />
        <Route path="/keluarga/:id" element={<DetailKeluarga />} />
        <Route path="/asuhan" element={<Asuhan />} />
        <Route path="/visit" element={<HomeVisit />} />
        <Route path="/laporan" element={<Laporan />} />
      </Route>
    </Routes>
  );
}

export default App;
import React from 'react';
import { Navigate } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';

export default function ProtectedRoute({ children }) {
  const { user } = useAuth();
  return user ? children : <Navigate to="/login" />;
}
import React, { useState } from 'react';
import { Outlet } from 'react-router-dom';
import Navbar from './Navbar';
import Sidebar from './Sidebar';

export default function Layout() {
  const [sidebarOpen, setSidebarOpen] = useState(false);

  return (
    <div className="min-h-screen bg-gray-50">
      <Navbar onMenuClick={() => setSidebarOpen(!sidebarOpen)} />
      <div className="flex">
        <Sidebar isOpen={sidebarOpen} onClose={() => setSidebarOpen(false)} />
        <main className="flex-1 p-4 lg:p-8 pt-20 lg:pt-24 max-w-7xl mx-auto w-full">
          <Outlet />
        </main>
      </div>
    </div>
  );
}
import React from 'react';
import { Menu, LogOut, Stethoscope } from 'lucide-react';
import { useAuth } from '../context/AuthContext';

export default function Navbar({ onMenuClick }) {
  const { user, logout } = useAuth();

  return (
    <nav className="fixed top-0 left-0 right-0 bg-white border-b border-gray-200 z-50 h-16">
      <div className="max-w-7xl mx-auto px-4 h-full flex items-center justify-between">
        <div className="flex items-center gap-3">
          <button onClick={onMenuClick} className="lg:hidden p-2 hover:bg-gray-100 rounded-lg">
            <Menu size={20} />
          </button>
          <div className="flex items-center gap-2">
            <Stethoscope className="text-primary-600" size={24} />
            <div>
              <h1 className="font-bold text-gray-900 text-sm lg:text-base leading-tight">E-Asuhan Keperawatan</h1>
              <p className="text-[10px] text-gray-500 hidden sm:block">Komunitas & Keluarga</p>
            </div>
          </div>
        </div>
        <div className="flex items-center gap-3">
          <div className="text-right hidden sm:block">
            <p className="text-sm font-medium text-gray-900">{user?.nama}</p>
            <p className="text-xs text-gray-500 capitalize">{user?.role}</p>
          </div>
          <button onClick={logout} className="p-2 text-gray-500 hover:text-danger-500 hover:bg-danger-50 rounded-lg transition-colors">
            <LogOut size={20} />
          </button>
        </div>
      </div>
    </nav>
  );
}
import React from 'react';
import { NavLink } from 'react-router-dom';
import { X, LayoutDashboard, Users, ClipboardList, MapPin, FileBarChart } from 'lucide-react';

const menuItems = [
  { path: '/', label: 'Dashboard', icon: LayoutDashboard },
  { path: '/keluarga', label: 'Data Keluarga', icon: Users },
  { path: '/asuhan', label: 'Asuhan Keperawatan', icon: ClipboardList },
  { path: '/visit', label: 'Home Visit', icon: MapPin },
  { path: '/laporan', label: 'Laporan', icon: FileBarChart },
];

export default function Sidebar({ isOpen, onClose }) {
  return (
    <>
      {isOpen && (
        <div className="fixed inset-0 bg-black/50 z-40 lg:hidden" onClick={onClose} />
      )}
      <aside className={`
        fixed lg:static inset-y-0 left-0 z-50 w-64 bg-white border-r border-gray-200 transform transition-transform duration-200 ease-in-out
        ${isOpen ? 'translate-x-0' : '-translate-x-full lg:translate-x-0'}
      `}>
        <div className="flex items-center justify-between p-4 lg:hidden">
          <span className="font-bold text-gray-900">Menu</span>
          <button onClick={onClose} className="p-2 hover:bg-gray-100 rounded-lg">
            <X size={20} />
          </button>
        </div>
        <nav className="p-4 space-y-1">
          {menuItems.map((item) => (
            <NavLink
              key={item.path}
              to={item.path}
              onClick={onClose}
              className={({ isActive }) => `
                flex items-center gap-3 px-3 py-2.5 rounded-lg text-sm font-medium transition-colors
                ${isActive 
                  ? 'bg-primary-50 text-primary-700' 
                  : 'text-gray-600 hover:bg-gray-50 hover:text-gray-900'}
              `}
            >
              <item.icon size={18} />
              {item.label}
            </NavLink>
          ))}
        </nav>
      </aside>
    </>
  );
}
import React, { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import { Stethoscope, Eye, EyeOff } from 'lucide-react';
import { useAuth } from '../context/AuthContext';

export default function Login() {
  const [username, setUsername] = useState('');
  const [password, setPassword] = useState('');
  const [showPass, setShowPass] = useState(false);
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);
  const { login } = useAuth();
  const navigate = useNavigate();

  const handleSubmit = async (e) => {
    e.preventDefault();
    setLoading(true);
    setError('');
    try {
      await login(username, password);
      navigate('/');
    } catch (err) {
      setError(err.response?.data?.message || 'Login gagal');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-gradient-to-br from-primary-50 to-blue-100 p-4">
      <div className="w-full max-w-md">
        <div className="card">
          <div className="text-center mb-8">
            <div className="inline-flex items-center justify-center w-16 h-16 bg-primary-100 rounded-2xl mb-4">
              <Stethoscope className="text-primary-600" size={32} />
            </div>
            <h2 className="text-2xl font-bold text-gray-900">E-Asuhan Keperawatan</h2>
            <p className="text-sm text-gray-500 mt-1">Komunitas dan Keluarga</p>
          </div>

          {error && (
            <div className="mb-4 p-3 bg-danger-50 text-danger-600 text-sm rounded-lg border border-danger-200">
              {error}
            </div>
          )}

          <form onSubmit={handleSubmit} className="space-y-4">
            <div>
              <label className="label">Username</label>
              <input
                type="text"
                value={username}
                onChange={(e) => setUsername(e.target.value)}
                className="input-field"
                placeholder="Masukkan username"
                required
              />
            </div>
            <div>
              <label className="label">Password</label>
              <div className="relative">
                <input
                  type={showPass ? 'text' : 'password'}
                  value={password}
                  onChange={(e) => setPassword(e.target.value)}
                  className="input-field pr-10"
                  placeholder="Masukkan password"
                  required
                />
                <button
                  type="button"
                  onClick={() => setShowPass(!showPass)}
                  className="absolute right-3 top-1/2 -translate-y-1/2 text-gray-400 hover:text-gray-600"
                >
                  {showPass ? <EyeOff size={18} /> : <Eye size={18} />}
                </button>
              </div>
            </div>
            <button
              type="submit"
              disabled={loading}
              className="w-full btn-primary py-2.5 flex items-center justify-center gap-2"
            >
              {loading ? (
                <div className="animate-spin rounded-full h-5 w-5 border-b-2 border-white"></div>
              ) : 'Masuk'}
            </button>
          </form>

          <div className="mt-6 p-3 bg-gray-50 rounded-lg text-xs text-gray-500 space-y-1">
            <p className="font-medium text-gray-700">Demo Login:</p>
            <p>Admin: <span className="font-mono text-primary-600">admin / admin123</span></p>
            <p>Perawat: <span className="font-mono text-primary-600">perawat1 / perawat123</span></p>
          </div>
        </div>
      </div>
    </div>
  );
}
import React, { useEffect, useState } from 'react';
import { Users, Home, Activity, MapPin, AlertTriangle } from 'lucide-react';
import { BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer, PieChart, Pie, Cell } from 'recharts';
import api from '../utils/api';

const COLORS = ['#22c55e', '#f59e0b', '#ef4444'];

export default function Dashboard() {
  const [stats, setStats] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    api.get('/dashboard/stats').then(res => {
      setStats(res.data);
      setLoading(false);
    });
  }, []);

  if (loading) return <div className="text-center py-12">Memuat data...</div>;

  const statCards = [
    { label: 'Total Keluarga', value: stats.total_keluarga, icon: Home, color: 'bg-primary-50 text-primary-600' },
    { label: 'Total Pasien', value: stats.total_pasien, icon: Users, color: 'bg-secondary-50 text-secondary-600' },
    { label: 'Asuhan Aktif', value: stats.asuhan_aktif, icon: Activity, color: 'bg-warning-50 text-warning-600' },
    { label: 'Visit Terencana', value: stats.visit_terencana, icon: MapPin, color: 'bg-purple-50 text-purple-600' },
    { label: 'Risiko Tinggi', value: stats.keluarga_risiko_tinggi, icon: AlertTriangle, color: 'bg-danger-50 text-danger-600' },
  ];

  return (
    <div>
      <h1 className="page-title">Dashboard</h1>
      <p className="page-subtitle">Ringkasan asuhan keperawatan komunitas dan keluarga</p>

      <div className="grid grid-cols-2 lg:grid-cols-5 gap-4 mb-8">
        {statCards.map((card, i) => (
          <div key={i} className="card p-4">
            <div className={`inline-flex p-2 rounded-lg ${card.color} mb-3`}>
              <card.icon size={20} />
            </div>
            <p className="text-2xl font-bold text-gray-900">{card.value}</p>
            <p className="text-xs text-gray-500 mt-1">{card.label}</p>
          </div>
        ))}
      </div>

      <div className="grid lg:grid-cols-2 gap-6">
        <div className="card">
          <h3 className="font-bold text-gray-900 mb-4">Distribusi Risiko Keluarga</h3>
          <ResponsiveContainer width="100%" height={250}>
            <PieChart>
              <Pie
                data={stats.distribusi_risiko}
                cx="50%"
                cy="50%"
                innerRadius={60}
                outerRadius={80}
                paddingAngle={5}
                dataKey="total"
                nameKey="status_risiko"
              >
                {stats.distribusi_risiko.map((entry, index) => (
                  <Cell key={`cell-${index}`} fill={COLORS[index % COLORS.length]} />
                ))}
              </Pie>
              <Tooltip />
            </PieChart>
          </ResponsiveContainer>
          <div className="flex justify-center gap-4 mt-2 text-xs">
            {stats.distribusi_risiko.map((item, i) => (
              <div key={i} className="flex items-center gap-1">
                <div className="w-3 h-3 rounded-full" style={{ backgroundColor: COLORS[i % COLORS.length] }} />
                <span className="capitalize">{item.status_risiko} ({item.total})</span>
              </div>
            ))}
          </div>
        </div>

        <div className="card">
          <h3 className="font-bold text-gray-900 mb-4">Program Kesehatan</h3>
          <ResponsiveContainer width="100%" height={250}>
            <BarChart data={stats.distribusi_program}>
              <CartesianGrid strokeDasharray="3 3" />
              <XAxis dataKey="kategori" tick={{fontSize: 12}} />
              <YAxis />
              <Tooltip />
              <Bar dataKey="total" fill="#0ea5e9" radius={[4, 4, 0, 0]} />
            </BarChart>
          </ResponsiveContainer>
        </div>
      </div>
    </div>
  );
}
import React, { useEffect, useState } from 'react';
import { Link } from 'react-router-dom';
import { Search, Plus, Users, ChevronRight, MapPin } from 'lucide-react';
import api from '../utils/api';

export default function Keluarga() {
  const [keluarga, setKeluarga] = useState([]);
  const [search, setSearch] = useState('');
  const [showForm, setShowForm] = useState(false);
  const [formData, setFormData] = useState({
    no_kk: '', nama_kepala_keluarga: '', alamat: '', rt: '', rw: '', desa: '', kecamatan: '', kabupaten: '', provinsi: '', kode_pos: ''
  });

  useEffect(() => { fetchData(); }, [search]);

  const fetchData = async () => {
    const res = await api.get('/keluarga', { params: { search } });
    setKeluarga(res.data);
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    await api.post('/keluarga', formData);
    setShowForm(false);
    setFormData({ no_kk: '', nama_kepala_keluarga: '', alamat: '', rt: '', rw: '', desa: '', kecamatan: '', kabupaten: '', provinsi: '', kode_pos: '' });
    fetchData();
  };

  const getRisikoBadge = (status) => {
    const styles = {
      rendah: 'bg-secondary-100 text-secondary-700',
      sedang: 'bg-warning-100 text-warning-700',
      tinggi: 'bg-danger-100 text-danger-700'
    };
    return <span className={`px-2 py-0.5 rounded-full text-xs font-medium capitalize ${styles[status] || styles.rendah}`}>{status}</span>;
  };

  return (
    <div>
      <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
        <div>
          <h1 className="page-title">Data Keluarga</h1>
          <p className="page-subtitle">Manajemen data keluarga dan anggota</p>
        </div>
        <button onClick={() => setShowForm(true)} className="btn-primary flex items-center gap-2">
          <Plus size={16} /> Tambah Keluarga
        </button>
      </div>

      <div className="relative mb-6">
        <Search className="absolute left-3 top-1/2 -translate-y-1/2 text-gray-400" size={18} />
        <input
          type="text"
          placeholder="Cari no KK, nama kepala keluarga, atau alamat..."
          value={search}
          onChange={(e) => setSearch(e.target.value)}
          className="input-field pl-10"
        />
      </div>

      {showForm && (
        <div className="fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4">
          <div className="bg-white rounded-xl w-full max-w-lg max-h-[90vh] overflow-y-auto">
            <div className="p-6 border-b border-gray-200 flex justify-between items-center">
              <h3 className="font-bold text-lg">Tambah Keluarga Baru</h3>
              <button onClick={() => setShowForm(false)} className="text-gray-400 hover:text-gray-600">&times;</button>
            </div>
            <form onSubmit={handleSubmit} className="p-6 space-y-4">
              <div className="grid grid-cols-2 gap-4">
                <div className="col-span-2">
                  <label className="label">No. Kartu Keluarga</label>
                  <input required className="input-field" value={formData.no_kk} onChange={e => setFormData({...formData, no_kk: e.target.value})} />
                </div>
                <div className="col-span-2">
                  <label className="label">Nama Kepala Keluarga</label>
                  <input required className="input-field" value={formData.nama_kepala_keluarga} onChange={e => setFormData({...formData, nama_kepala_keluarga: e.target.value})} />
                </div>
                <div className="col-span-2">
                  <label className="label">Alamat Lengkap</label>
                  <textarea required className="input-field" rows={2} value={formData.alamat} onChange={e => setFormData({...formData, alamat: e.target.value})} />
                </div>
                <div><label className="label">RT</label><input className="input-field" value={formData.rt} onChange={e => setFormData({...formData, rt: e.target.value})} /></div>
                <div><label className="label">RW</label><input className="input-field" value={formData.rw} onChange={e => setFormData({...formData, rw: e.target.value})} /></div>
                <div><label className="label">Desa/Kelurahan</label><input className="input-field" value={formData.desa} onChange={e => setFormData({...formData, desa: e.target.value})} /></div>
                <div><label className="label">Kecamatan</label><input className="input-field" value={formData.kecamatan} onChange={e => setFormData({...formData, kecamatan: e.target.value})} /></div>
                <div><label className="label">Kabupaten/Kota</label><input className="input-field" value={formData.kabupaten} onChange={e => setFormData({...formData, kabupaten: e.target.value})} /></div>
                <div><label className="label">Provinsi</label><input className="input-field" value={formData.provinsi} onChange={e => setFormData({...formData, provinsi: e.target.value})} /></div>
              </div>
              <div className="pt-4 flex gap-3">
                <button type="button" onClick={() => setShowForm(false)} className="btn-secondary flex-1">Batal</button>
                <button type="submit" className="btn-primary flex-1">Simpan</button>
              </div>
            </form>
          </div>
        </div>
      )}

      <div className="space-y-3">
        {keluarga.map((k) => (
          <Link key={k.id} to={`/keluarga/${k.id}`} className="card flex items-center justify-between hover:shadow-md transition-shadow group">
            <div className="flex items-start gap-4">
              <div className="p-3 bg-primary-50 rounded-xl">
                <Users className="text-primary-600" size={20} />
              </div>
              <div>
                <h3 className="font-semibold text-gray-900 group-hover:text-primary-600 transition-colors">{k.nama_kepala_keluarga}</h3>
                <p className="text-sm text-gray-500 mt-0.5">KK: {k.no_kk}</p>
                <div className="flex items-center gap-1 mt-1.5 text-xs text-gray-400">
                  <MapPin size={12} />
                  <span className="line-clamp-1">{k.alamat}, {k.desa}</span>
                </div>
              </div>
            </div>
            <div className="flex items-center gap-3">
              {getRisikoBadge(k.status_risiko)}
              <ChevronRight size={18} className="text-gray-300 group-hover:text-primary-500" />
            </div>
          </Link>
        ))}
        {keluarga.length === 0 && (
          <div className="text-center py-12 text-gray-400">
            <Users size={48} className="mx-auto mb-3 opacity-50" />
            <p>Belum ada data keluarga</p>
          </div>
        )}
      </div>
    </div>
  );
}
import React, { useEffect, useState } from 'react';
import { useParams, useNavigate } from 'react-router-dom';
import { ArrowLeft, Users, Plus, Trash2, Heart, Baby, User } from 'lucide-react';
import api from '../utils/api';

export default function DetailKeluarga() {
  const { id } = useParams();
  const navigate = useNavigate();
  const [data, setData] = useState(null);
  const [showAddAnggota, setShowAddAnggota] = useState(false);
  const [anggotaForm, setAnggotaForm] = useState({
    nik: '', nama: '', jenis_kelamin: 'L', tempat_lahir: '', tanggal_lahir: '',
    status_perkawinan: '', hubungan_dalam_keluarga: '', pendidikan: '', pekerjaan: '',
    agama: '', golongan_darah: '', no_bpjs: '', telepon: ''
  });

  useEffect(() => { fetchData(); }, [id]);

  const fetchData = async () => {
    const res = await api.get(`/keluarga/${id}`);
    setData(res.data);
  };

  const handleAddAnggota = async (e) => {
    e.preventDefault();
    await api.post('/anggota', { ...anggotaForm, keluarga_id: id });
    setShowAddAnggota(false);
    setAnggotaForm({ nik: '', nama: '', jenis_kelamin: 'L', tempat_lahir: '', tanggal_lahir: '', status_perkawinan: '', hubungan_dalam_keluarga: '', pendidikan: '', pekerjaan: '', agama: '', golongan_darah: '', no_bpjs: '', telepon: '' });
    fetchData();
  };

  const handleDeleteAnggota = async (anggotaId) => {
    if (!confirm('Hapus anggota keluarga ini?')) return;
    await api.delete(`/anggota/${anggotaId}`);
    fetchData();
  };

  const getIcon = (hubungan) => {
    if (hubungan?.toLowerCase().includes('anak')) return <Baby size={16} />;
    if (hubungan?.toLowerCase().includes('istri') || hubungan?.toLowerCase().includes('suami')) return <Heart size={16} />;
    return <User size={16} />;
  };

  if (!data) return <div className="text-center py-12">Memuat...</div>;

  return (
    <div>
      <button onClick={() => navigate(-1)} className="flex items-center gap-2 text-sm text-gray-500 hover:text-gray-900 mb-4">
        <ArrowLeft size={16} /> Kembali
      </button>

      <div className="card mb-6">
        <div className="flex items-start justify-between">
          <div>
            <h1 className="text-xl font-bold text-gray-900">{data.nama_kepala_keluarga}</h1>
            <p className="text-sm text-gray-500 mt-1">No. KK: {data.no_kk}</p>
            <p className="text-sm text-gray-500 mt-0.5">{data.alamat}, RT {data.rt}/RW {data.rw}, {data.desa}, {data.kecamatan}</p>
          </div>
          <span className={`px-3 py-1 rounded-full text-xs font-medium capitalize
            ${data.status_risiko === 'tinggi' ? 'bg-danger-100 text-danger-700' : 
              data.status_risiko === 'sedang' ? 'bg-warning-100 text-warning-700' : 'bg-secondary-100 text-secondary-700'}`}>
            Risiko {data.status_risiko}
          </span>
        </div>
      </div>

      <div className="flex items-center justify-between mb-4">
        <h2 className="font-bold text-gray-900">Anggota Keluarga ({data.anggota?.length || 0})</h2>
        <button onClick={() => setShowAddAnggota(true)} className="btn-primary flex items-center gap-2 text-xs">
          <Plus size={14} /> Tambah Anggota
        </button>
      </div>

      {showAddAnggota && (
        <div className="card mb-4 border-primary-200 bg-primary-50/30">
          <form onSubmit={handleAddAnggota} className="space-y-3">
            <div className="grid grid-cols-2 md:grid-cols-3 gap-3">
              <div className="col-span-2 md:col-span-1"><label className="label text-xs">NIK</label><input required className="input-field text-sm" value={anggotaForm.nik} onChange={e => setAnggotaForm({...anggotaForm, nik: e.target.value})} /></div>
              <div className="col-span-2 md:col-span-2"><label className="label text-xs">Nama Lengkap</label><input required className="input-field text-sm" value={anggotaForm.nama} onChange={e => setAnggotaForm({...anggotaForm, nama: e.target.value})} /></div>
              <div><label className="label text-xs">Jenis Kelamin</label><select className="input-field text-sm" value={anggotaForm.jenis_kelamin} onChange={e => setAnggotaForm({...anggotaForm, jenis_kelamin: e.target.value})}><option value="L">Laki-laki</option><option value="P">Perempuan</option></select></div>
              <div><label className="label text-xs">Tgl Lahir</label><input type="date" className="input-field text-sm" value={anggotaForm.tanggal_lahir} onChange={e => setAnggotaForm({...anggotaForm, tanggal_lahir: e.target.value})} /></div>
              <div><label className="label text-xs">Hubungan</label><input className="input-field text-sm" placeholder="Kepala Keluarga/Anak/Istri" value={anggotaForm.hubungan_dalam_keluarga} onChange={e => setAnggotaForm({...anggotaForm, hubungan_dalam_keluarga: e.target.value})} /></div>
              <div><label className="label text-xs">Gol. Darah</label><input className="input-field text-sm" value={anggotaForm.golongan_darah} onChange={e => setAnggotaForm({...anggotaForm, golongan_darah: e.target.value})} /></div>
              <div><label className="label text-xs">No. BPJS</label><input className="input-field text-sm" value={anggotaForm.no_bpjs} onChange={e => setAnggotaForm({...anggotaForm, no_bpjs: e.target.value})} /></div>
              <div><label className="label text-xs">Pendidikan</label><input className="input-field text-sm" value={anggotaForm.pendidikan} onChange={e => setAnggotaForm({...anggotaForm, pendidikan: e.target.value})} /></div>
            </div>
            <div className="flex gap-2 pt-2">
              <button type="button" onClick={() => setShowAddAnggota(false)} className="btn-secondary text-xs">Batal</button>
              <button type="submit" className="btn-primary text-xs">Simpan Anggota</button>
            </div>
          </form>
        </div>
      )}

      <div className="grid sm:grid-cols-2 gap-3">
        {data.anggota?.map((a) => (
          <div key={a.id} className="card flex items-center justify-between">
            <div className="flex items-center gap-3">
              <div className="w-10 h-10 bg-gray-100 rounded-full flex items-center justify-center text-gray-500">
                {getIcon(a.hubungan_dalam_keluarga)}
              </div>
              <div>
                <p className="font-medium text-sm text-gray-900">{a.nama}</p>
                <p className="text-xs text-gray-500">{a.hubungan_dalam_keluarga} • {a.jenis_kelamin === 'L' ? 'Laki-laki' : 'Perempuan'} • {a.golongan_darah || '-'}</p>
              </div>
            </div>
            <button onClick={() => handleDeleteAnggota(a.id)} className="p-2 text-gray-400 hover:text-danger-500 hover:bg-danger-50 rounded-lg">
              <Trash2 size={14} />
            </button>
          </div>
        ))}
      </div>
    </div>
  );
}
import React, { useEffect, useState } from 'react';
import { Link } from 'react-router-dom';
import { Plus, Search, ClipboardList, Calendar, User } from 'lucide-react';
import api from '../utils/api';

const NANDA_OPTIONS = [
  'Ineffective health maintenance',
  'Imbalanced nutrition: less than body requirements',
  'Risk for unstable blood glucose level',
  'Deficient fluid volume',
  'Impaired gas exchange',
  'Activity intolerance',
  'Acute pain',
  'Chronic pain',
  'Impaired skin integrity',
  'Risk for falls',
  'Risk for infection',
  'Ineffective coping',
  'Anxiety',
  'Caregiver role strain',
  'Dysfunctional family processes',
  'Deficient knowledge',
  'Readiness for enhanced knowledge'
];

const NIC_OPTIONS = [
  'Health education',
  'Nutrition management',
  'Fluid management',
  'Oxygen therapy',
  'Pain management',
  'Fall prevention',
  'Infection control',
  'Wound care',
  'Coping enhancement',
  'Anxiety reduction',
  'Family support',
  'Teaching: Individual',
  'Exercise promotion',
  'Medication management',
  'Home maintenance assistance'
];

const NOC_OPTIONS = [
  'Knowledge: Health behavior',
  'Nutritional status: Food intake',
  'Blood glucose level',
  'Hydration',
  'Respiratory status',
  'Activity tolerance',
  'Pain level',
  'Tissue integrity: Skin',
  'Fall prevention behavior',
  'Immune status',
  'Coping',
  'Anxiety level',
  'Family functioning',
  'Knowledge: Disease process'
];

export default function Asuhan() {
  const [asuhan, setAsuhan] = useState([]);
  const [showForm, setShowForm] = useState(false);
  const [search, setSearch] = useState('');
  const [formData, setFormData] = useState({
    anggota_id: '', tanggal_asuhan: new Date().toISOString().split('T')[0],
    keluhan_utama: '', diagnosis_nanda: '', klasifikasi_nanda: 'Health Promotion',
    tujuan_noc: '', kriteria_noc: '', intervensi_nic: '', implementasi: '', evaluasi: '', status_asuhan: 'aktif'
  });
  const [anggotaList, setAnggotaList] = useState([]);

  useEffect(() => {
    fetchData();
    fetchAnggota();
  }, []);

  const fetchData = async () => {
    const res = await api.get('/asuhan');
    setAsuhan(res.data);
  };

  const fetchAnggota = async () => {
    // Simplified: fetch all anggota for dropdown
    const res = await api.get('/keluarga');
    let allAnggota = [];
    for (const k of res.data.slice(0, 10)) {
      const detail = await api.get(`/keluarga/${k.id}`);
      allAnggota = [...allAnggota, ...(detail.data.anggota || []).map(a => ({...a, nama_kk: k.nama_kepala_keluarga}))];
    }
    setAnggotaList(allAnggota);
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    await api.post('/asuhan', formData);
    setShowForm(false);
    fetchData();
  };

  const filtered = asuhan.filter(a => 
    a.nama_pasien?.toLowerCase().includes(search.toLowerCase()) ||
    a.diagnosis_nanda?.toLowerCase().includes(search.toLowerCase())
  );

  return (
    <div>
      <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
        <div>
          <h1 className="page-title">Asuhan Keperawatan</h1>
          <p className="page-subtitle">Pencatatan NANDA-I, NIC, NOC</p>
        </div>
        <button onClick={() => setShowForm(true)} className="btn-primary flex items-center gap-2">
          <Plus size={16} /> Catat Asuhan
        </button>
      </div>

      <div className="relative mb-6">
        <Search className="absolute left-3 top-1/2 -translate-y-1/2 text-gray-400" size={18} />
        <input type="text" placeholder="Cari pasien atau diagnosis..." value={search} onChange={e => setSearch(e.target.value)} className="input-field pl-10" />
      </div>

      {showForm && (
        <div className="fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4">
          <div className="bg-white rounded-xl w-full max-w-2xl max-h-[90vh] overflow-y-auto">
            <div className="p-6 border-b border-gray-200">
              <h3 className="font-bold text-lg">Catatan Asuhan Keperawatan</h3>
            </div>
            <form onSubmit={handleSubmit} className="p-6 space-y-4">
              <div className="grid grid-cols-2 gap-4">
                <div className="col-span-2">
                  <label className="label">Pasien</label>
                  <select required className="input-field" value={formData.anggota_id} onChange={e => setFormData({...formData, anggota_id: e.target.value})}>
                    <option value="">Pilih Pasien</option>
                    {anggotaList.map(a => (
                      <option key={a.id} value={a.id}>{a.nama} (KK: {a.nama_kk})</option>
                    ))}
                  </select>
                </div>
                <div>
                  <label className="label">Tanggal Asuhan</label>
                  <input type="date" required className="input-field" value={formData.tanggal_asuhan} onChange={e => setFormData({...formData, tanggal_asuhan: e.target.value})} />
                </div>
                <div>
                  <label className="label">Klasifikasi NANDA</label>
                  <select className="input-field" value={formData.klasifikasi_nanda} onChange={e => setFormData({...formData, klasifikasi_nanda: e.target.value})}>
                    <option>Health Promotion</option><option>Nutrition</option><option>Elimination/Exchange</option>
                    <option>Activity/Rest</option><option>Perception/Cognition</option><option>Self-Perception</option>
                    <option>Role Relationship</option><option>Coping/Stress Tolerance</option><option>Safety/Protection</option>
                    <option>Comfort</option><option>Growth/Development</option>
                  </select>
                </div>
                <div className="col-span-2">
                  <label className="label">Diagnosis NANDA-I</label>
                  <select className="input-field" value={formData.diagnosis_nanda} onChange={e => setFormData({...formData, diagnosis_nanda: e.target.value})}>
                    <option value="">Pilih Diagnosis</option>
                    {NANDA_OPTIONS.map(n => <option key={n} value={n}>{n}</option>)}
                  </select>
                </div>
                <div className="col-span-2">
                  <label className="label">Keluhan Utama & Riwayat</label>
                  <textarea className="input-field" rows={2} placeholder="Keluhan utama pasien..." value={formData.keluhan_utama} onChange={e => setFormData({...formData, keluhan_utama: e.target.value})} />
                </div>
                <div>
                  <label className="label">Intervensi NIC</label>
                  <select className="input-field" value={formData.intervensi_nic} onChange={e => setFormData({...formData, intervensi_nic: e.target.value})}>
                    <option value="">Pilih Intervensi</option>
                    {NIC_OPTIONS.map(n => <option key={n} value={n}>{n}</option>)}
                  </select>
                </div>
                <div>
                  <label className="label">Tujuan NOC</label>
                  <select className="input-field" value={formData.tujuan_noc} onChange={e => setFormData({...formData, tujuan_noc: e.target.value})}>
                    <option value="">Pilih Outcome</option>
                    {NOC_OPTIONS.map(n => <option key={n} value={n}>{n}</option>)}
                  </select>
                </div>
                <div className="col-span-2">
                  <label className="label">Implementasi</label>
                  <textarea className="input-field" rows={3} placeholder="Deskripsikan tindakan keperawatan yang dilakukan..." value={formData.implementasi} onChange={e => setFormData({...formData, implementasi: e.target.value})} />
                </div>
                <div>
                  <label className="label">Status</label>
                  <select className="input-field" value={formData.status_asuhan} onChange={e => setFormData({...formData, status_asuhan: e.target.value})}>
                    <option value="aktif">Aktif</option><option value="selesai">Selesai</option><option value="dirujuk">Dirujuk</option>
                  </select>
                </div>
              </div>
              <div className="pt-4 flex gap-3">
                <button type="button" onClick={() => setShowForm(false)} className="btn-secondary flex-1">Batal</button>
                <button type="submit" className="btn-primary flex-1">Simpan Asuhan</button>
              </div>
            </form>
          </div>
        </div>
      )}

      <div className="space-y-3">
        {filtered.map((a) => (
          <div key={a.id} className="card">
            <div className="flex items-start justify-between">
              <div className="flex items-start gap-3">
                <div className="p-2 bg-primary-50 rounded-lg">
                  <ClipboardList className="text-primary-600" size={18} />
                </div>
                <div>
                  <h3 className="font-semibold text-sm text-gray-900">{a.nama_pasien}</h3>
                  <p className="text-xs text-gray-500 mt-0.5">{a.diagnosis_nanda}</p>
                  <div className="flex items-center gap-3 mt-2 text-xs text-gray-400">
                    <span className="flex items-center gap-1"><Calendar size={12} /> {a.tanggal_asuhan}</span>
                    <span className="flex items-center gap-1"><User size={12} /> {a.nama_perawat}</span>
                  </div>
                </div>
              </div>
              <span className={`px-2 py-0.5 rounded-full text-xs font-medium capitalize
                ${a.status_asuhan === 'aktif' ? 'bg-primary-100 text-primary-700' : 
                  a.status_asuhan === 'selesai' ? 'bg-secondary-100 text-secondary-700' : 'bg-warning-100 text-warning-700'}`}>
                {a.status_asuhan}
              </span>
            </div>
            {a.implementasi && (
              <div className="mt-3 pt-3 border-t border-gray-100 text-sm text-gray-600">
                <p className="font-medium text-xs text-gray-500 mb-1">Implementasi:</p>
                <p className="text-xs line-clamp-2">{a.implementasi}</p>
              </div>
            )}
          </div>
        ))}
        {filtered.length === 0 && (
          <div className="text-center py-12 text-gray-400">
            <ClipboardList size={48} className="mx-auto mb-3 opacity-50" />
            <p>Belum ada catatan asuhan</p>
          </div>
        )}
      </div>
    </div>
  );
}
import React, { useEffect, useState } from 'react';
import { MapPin, Plus, Calendar, Clock, CheckCircle, Navigation } from 'lucide-react';
import api from '../utils/api';

export default function HomeVisit() {
  const [visits, setVisits] = useState([]);
  const [keluargaList, setKeluargaList] = useState([]);
  const [showForm, setShowForm] = useState(false);
  const [formData, setFormData] = useState({
    keluarga_id: '', tanggal_visit: new Date().toISOString().split('T')[0],
    waktu_mulai: '', waktu_selesai: '', tujuan_visit: '', hasil_assessment: '',
    tindak_lanjut: '', koordinat_visit: '', status_visit: 'terencana'
  });

  useEffect(() => {
    fetchData();
    api.get('/keluarga').then(res => setKeluargaList(res.data));
  }, []);

  const fetchData = async () => {
    const res = await api.get('/visit');
    setVisits(res.data);
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    await api.post('/visit', formData);
    setShowForm(false);
    fetchData();
  };

  const getStatusColor = (status) => ({
    terencana: 'bg-gray-100 text-gray-700',
    berlangsung: 'bg-primary-100 text-primary-700',
    selesai: 'bg-secondary-100 text-secondary-700',
    dibatalkan: 'bg-danger-100 text-danger-700'
  }[status] || 'bg-gray-100 text-gray-700');

  return (
    <div>
      <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
        <div>
          <h1 className="page-title">Home Visit</h1>
          <p className="page-subtitle">Jadwal dan hasil kunjungan rumah</p>
        </div>
        <button onClick={() => setShowForm(true)} className="btn-primary flex items-center gap-2">
          <Plus size={16} /> Jadwalkan Visit
        </button>
      </div>

      {showForm && (
        <div className="fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4">
          <div className="bg-white rounded-xl w-full max-w-lg">
            <div className="p-6 border-b border-gray-200">
              <h3 className="font-bold text-lg">Jadwal Home Visit</h3>
            </div>
            <form onSubmit={handleSubmit} className="p-6 space-y-4">
              <div>
                <label className="label">Keluarga</label>
                <select required className="input-field" value={formData.keluarga_id} onChange={e => setFormData({...formData, keluarga_id: e.target.value})}>
                  <option value="">Pilih Keluarga</option>
                  {keluargaList.map(k => <option key={k.id} value={k.id}>{k.nama_kepala_keluarga} - {k.alamat}</option>)}
                </select>
              </div>
              <div className="grid grid-cols-3 gap-3">
                <div><label className="label">Tanggal</label><input type="date" required className="input-field" value={formData.tanggal_visit} onChange={e => setFormData({...formData, tanggal_visit: e.target.value})} /></div>
                <div><label className="label">Mulai</label><input type="time" className="input-field" value={formData.waktu_mulai} onChange={e => setFormData({...formData, waktu_mulai: e.target.value})} /></div>
                <div><label className="label">Selesai</label><input type="time" className="input-field" value={formData.waktu_selesai} onChange={e => setFormData({...formData, waktu_selesai: e.target.value})} /></div>
              </div>
              <div><label className="label">Tujuan Visit</label><input className="input-field" placeholder="Pemeriksaan lansia, follow up TB, dll" value={formData.tujuan_visit} onChange={e => setFormData({...formData, tujuan_visit: e.target.value})} /></div>
              <div><label className="label">Koordinat (opsional)</label><input className="input-field" placeholder="-6.1234, 106.5678" value={formData.koordinat_visit} onChange={e => setFormData({...formData, koordinat_visit: e.target.value})} /></div>
              <div className="pt-2 flex gap-3">
                <button type="button" onClick={() => setShowForm(false)} className="btn-secondary flex-1">Batal</button>
                <button type="submit" className="btn-primary flex-1">Simpan Jadwal</button>
              </div>
            </form>
          </div>
        </div>
      )}

      <div className="space-y-3">
        {visits.map((v) => (
          <div key={v.id} className="card">
            <div className="flex items-start justify-between">
              <div className="flex items-start gap-3">
                <div className="p-2 bg-primary-50 rounded-lg">
                  <MapPin className="text-primary-600" size={18} />
                </div>
                <div>
                  <h3 className="font-semibold text-sm text-gray-900">{v.nama_kepala_keluarga}</h3>
                  <p className="text-xs text-gray-500 mt-0.5">{v.alamat}</p>
                  <div className="flex items-center gap-3 mt-2 text-xs text-gray-400">
                    <span className="flex items-center gap-1"><Calendar size={12} /> {v.tanggal_visit}</span>
                    <span className="flex items-center gap-1"><Clock size={12} /> {v.waktu_mulai || '-'} s/d {v.waktu_selesai || '-'}</span>
                  </div>
                  {v.tujuan_visit && <p className="text-xs text-primary-600 mt-1.5 font-medium">Tujuan: {v.tujuan_visit}</p>}
                </div>
              </div>
              <div className="flex flex-col items-end gap-2">
                <span className={`px-2 py-0.5 rounded-full text-xs font-medium capitalize ${getStatusColor(v.status_visit)}`}>{v.status_visit}</span>
                {v.koordinat_visit && (
                  <a href={`https://www.google.com/maps?q=${v.koordinat_visit}`} target="_blank" rel="noreferrer" className="flex items-center gap-1 text-xs text-primary-600 hover:underline">
                    <Navigation size={10} /> Maps
                  </a>
                )}
              </div>
            </div>
          </div>
        ))}
        {visits.length === 0 && (
          <div className="text-center py-12 text-gray-400">
            <MapPin size={48} className="mx-auto mb-3 opacity-50" />
            <p>Belum ada jadwal home visit</p>
          </div>
        )}
      </div>
    </div>
  );
}
