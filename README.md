import React, { useState } from 'react';
import { Search, Check, X, Eye, DollarSign, Users, Briefcase, TrendingUp, FileText, AlertCircle, Download } from 'lucide-react';

const AdminPanel = () => {
  const [activeTab, setActiveTab] = useState('dashboard');
  const [selectedApplication, setSelectedApplication] = useState(null);

  // Mock data
  const stats = {
    pendingApplications: 12,
    totalProfessionals: 156,
    totalCustomers: 1247,
    totalBookings: 534,
    monthlyRevenue: 125400,
    platformFees: 12540
  };

  const pendingApplications = [
    {
      id: 1,
      firstName: 'Anders',
      lastName: 'Bergström',
      email: 'anders@abeletriska.se',
      phone: '070-123 45 67',
      companyName: 'AB Elektriska',
      companyType: 'Enskild firma',
      orgNumber: '123456-7890',
      services: ['Elektriker'],
      hourlyRate: 650,
      city: 'Stockholm',
      appliedAt: '2025-01-10',
      documents: {
        fSkatt: 'uploaded',
        insurance: 'uploaded',
        certificates: 'uploaded'
      }
    },
    {
      id: 2,
      firstName: 'Maria',
      lastName: 'Johansson',
      email: 'maria@tradgard.se',
      phone: '070-234 56 78',
      companyName: 'Trädgårdsmästarn AB',
      companyType: 'Aktiebolag',
      orgNumber: '556789-1234',
      services: ['Trädgård'],
      hourlyRate: 450,
      city: 'Göteborg',
      appliedAt: '2025-01-11',
      documents: {
        fSkatt: 'uploaded',
        insurance: 'uploaded',
        certificates: 'missing'
      }
    },
    {
      id: 3,
      firstName: 'Erik',
      lastName: 'Svensson',
      email: 'erik@fixitsnabbt.se',
      phone: '070-345 67 89',
      companyName: 'Fix-It Snabbt HB',
      companyType: 'Handelsbolag',
      orgNumber: '969696-9696',
      services: ['Bygg & Renovering', 'Snickare'],
      hourlyRate: 550,
      city: 'Malmö',
      appliedAt: '2025-01-12',
      documents: {
        fSkatt: 'uploaded',
        insurance: 'uploaded',
        certificates: 'uploaded'
      }
    }
  ];

  const recentBookings = [
    { id: 1, customer: 'Anna Andersson', professional: 'Anders Bergström', service: 'Elektriker', amount: 1950, status: 'completed', date: '2025-01-12' },
    { id: 2, customer: 'Johan Berg', professional: 'Maria Johansson', service: 'Trädgård', amount: 1350, status: 'in_progress', date: '2025-01-12' },
    { id: 3, customer: 'Sara Nilsson', professional: 'Erik Svensson', service: 'Renovering', amount: 4500, status: 'paid', date: '2025-01-11' }
  ];

  const renderDashboard = () => (
    <div className="p-6 space-y-6">
      <h1 className="text-3xl font-bold text-gray-800">Dashboard</h1>
      
      {/* Stats Grid */}
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <div className="bg-gradient-to-br from-yellow-400 to-orange-500 rounded-xl p-6 text-white shadow-lg">
          <div className="flex items-center justify-between mb-4">
            <AlertCircle className="w-8 h-8" />
            <span className="text-3xl font-bold">{stats.pendingApplications}</span>
          </div>
          <h3 className="text-lg font-semibold">Väntande ansökningar</h3>
          <p className="text-sm opacity-90">Behöver granskas</p>
        </div>

        <div className="bg-gradient-to-br from-blue-500 to-purple-600 rounded-xl p-6 text-white shadow-lg">
          <div className="flex items-center justify-between mb-4">
            <Briefcase className="w-8 h-8" />
            <span className="text-3xl font-bold">{stats.totalProfessionals}</span>
          </div>
          <h3 className="text-lg font-semibold">Aktiva hantverkare</h3>
          <p className="text-sm opacity-90">Godkända partners</p>
        </div>

        <div className="bg-gradient-to-br from-green-500 to-emerald-600 rounded-xl p-6 text-white shadow-lg">
          <div className="flex items-center justify-between mb-4">
            <Users className="w-8 h-8" />
            <span className="text-3xl font-bold">{stats.totalCustomers}</span>
          </div>
          <h3 className="text-lg font-semibold">Registrerade kunder</h3>
          <p className="text-sm opacity-90">Totalt antal</p>
        </div>

        <div className="bg-gradient-to-br from-pink-500 to-rose-600 rounded-xl p-6 text-white shadow-lg">
          <div className="flex items-center justify-between mb-4">
            <FileText className="w-8 h-8" />
            <span className="text-3xl font-bold">{stats.totalBookings}</span>
          </div>
          <h3 className="text-lg font-semibold">Totala bokningar</h3>
          <p className="text-sm opacity-90">All-time</p>
        </div>

        <div className="bg-gradient-to-br from-indigo-500 to-blue-600 rounded-xl p-6 text-white shadow-lg">
          <div className="flex items-center justify-between mb-4">
            <DollarSign className="w-8 h-8" />
            <span className="text-3xl font-bold">{stats.monthlyRevenue.toLocaleString('sv-SE')}</span>
          </div>
          <h3 className="text-lg font-semibold">Månadsintäkter (kr)</h3>
          <p className="text-sm opacity-90">Denna månad</p>
        </div>

        <div className="bg-gradient-to-br from-purple-500 to-pink-600 rounded-xl p-6 text-white shadow-lg">
          <div className="flex items-center justify-between mb-4">
            <TrendingUp className="w-8 h-8" />
            <span className="text-3xl font-bold">{stats.platformFees.toLocaleString('sv-SE')}</span>
          </div>
          <h3 className="text-lg font-semibold">Din provision (kr)</h3>
          <p className="text-sm opacity-90">10% av intäkter</p>
        </div>
      </div>

      {/* Recent Bookings */}
      <div className="bg-white rounded-xl shadow-md p-6">
        <h2 className="text-2xl font-bold text-gray-800 mb-4">Senaste bokningar</h2>
        <div className="overflow-x-auto">
          <table className="w-full">
            <thead>
              <tr className="border-b">
                <th className="text-left py-3 px-4">Kund</th>
                <th className="text-left py-3 px-4">Hantverkare</th>
                <th className="text-left py-3 px-4">Tjänst</th>
                <th className="text-left py-3 px-4">Belopp</th>
                <th className="text-left py-3 px-4">Status</th>
                <th className="text-left py-3 px-4">Datum</th>
              </tr>
            </thead>
            <tbody>
              {recentBookings.map(booking => (
                <tr key={booking.id} className="border-b hover:bg-gray-50">
                  <td className="py-3 px-4">{booking.customer}</td>
                  <td className="py-3 px-4">{booking.professional}</td>
                  <td className="py-3 px-4">{booking.service}</td>
                  <td className="py-3 px-4 font-semibold">{booking.amount} kr</td>
                  <td className="py-3 px-4">
                    <span className={`px-3 py-1 rounded-full text-xs font-semibold ${
                      booking.status === 'paid' ? 'bg-green-100 text-green-800' :
                      booking.status === 'completed' ? 'bg-blue-100 text-blue-800' :
                      'bg-yellow-100 text-yellow-800'
                    }`}>
                      {booking.status === 'paid' ? 'Betald' : booking.status === 'completed' ? 'Klar' : 'Pågående'}
                    </span>
                  </td>
                  <td className="py-3 px-4 text-gray-600">{booking.date}</td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      </div>
    </div>
  );

  const renderApplicationDetail = () => (
    <div className="fixed inset-0 bg-black/50 flex items-center justify-center z-50 p-4">
      <div className="bg-white rounded-2xl max-w-4xl w-full max-h-[90vh] overflow-y-auto">
        <div className="sticky top-0 bg-gradient-to-r from-purple-600 to-pink-600 text-white p-6 rounded-t-2xl">
          <div className="flex justify-between items-center">
            <h2 className="text-2xl font-bold">Granska ansökan</h2>
            <button onClick={() => setSelectedApplication(null)} className="text-white hover:bg-white/20 rounded-lg p-2">
              <X className="w-6 h-6" />
            </button>
          </div>
        </div>

        <div className="p-6 space-y-6">
          {/* Personal Info */}
          <div className="bg-gray-50 rounded-xl p-6">
            <h3 className="text-xl font-bold text-gray-800 mb-4">Kontaktperson</h3>
            <div className="grid grid-cols-2 gap-4">
              <div>
                <p className="text-sm text-gray-600 mb-1">Namn</p>
                <p className="font-semibold">{selectedApplication?.firstName} {selectedApplication?.lastName}</p>
              </div>
              <div>
                <p className="text-sm text-gray-600 mb-1">E-post</p>
                <p className="font-semibold">{selectedApplication?.email}</p>
              </div>
              <div>
                <p className="text-sm text-gray-600 mb-1">Telefon</p>
                <p className="font-semibold">{selectedApplication?.phone}</p>
              </div>
              <div>
                <p className="text-sm text-gray-600 mb-1">Stad</p>
                <p className="font-semibold">{selectedApplication?.city}</p>
              </div>
            </div>
          </div>

          {/* Company Info */}
          <div className="bg-gray-50 rounded-xl p-6">
            <h3 className="text-xl font-bold text-gray-800 mb-4">Företagsinformation</h3>
            <div className="grid grid-cols-2 gap-4">
              <div>
                <p className="text-sm text-gray-600 mb-1">Företagsnamn</p>
                <p className="font-semibold">{selectedApplication?.companyName}</p>
              </div>
              <div>
                <p className="text-sm text-gray-600 mb-1">Företagsform</p>
                <p className="font-semibold">{selectedApplication?.companyType}</p>
              </div>
              <div>
                <p className="text-sm text-gray-600 mb-1">Organisationsnummer</p>
                <p className="font-semibold">{selectedApplication?.orgNumber}</p>
              </div>
              <div>
                <p className="text-sm text-gray-600 mb-1">Timpris</p>
                <p className="font-semibold text-green-600">{selectedApplication?.hourlyRate} kr/tim</p>
              </div>
            </div>
          </div>

          {/* Services */}
          <div className="bg-gray-50 rounded-xl p-6">
            <h3 className="text-xl font-bold text-gray-800 mb-4">Tjänster</h3>
            <div className="flex flex-wrap gap-2">
              {selectedApplication?.services.map((service, idx) => (
                <span key={idx} className="bg-blue-100 text-blue-800 px-4 py-2 rounded-lg font-semibold">
                  {service}
                </span>
              ))}
            </div>
          </div>

          {/* Documents */}
          <div className="bg-gray-50 rounded-xl p-6">
            <h3 className="text-xl font-bold text-gray-800 mb-4">Dokument</h3>
            <div className="space-y-3">
              <div className="flex items-center justify-between p-4 bg-white rounded-lg">
                <div className="flex items-center gap-3">
                  <FileText className="w-6 h-6 text-blue-600" />
                  <div>
                    <p className="font-semibold">F-skattsedel / Registreringsbevis</p>
                    <p className="text-sm text-gray-600">Laddat upp {selectedApplication?.appliedAt}</p>
                  </div>
                </div>
                <button className="flex items-center gap-2 px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700">
                  <Eye className="w-4 h-4" />
                  Visa
                </button>
              </div>

              <div className="flex items-center justify-between p-4 bg-white rounded-lg">
                <div className="flex items-center gap-3">
                  <FileText className="w-6 h-6 text-blue-600" />
                  <div>
                    <p className="font-semibold">Ansvarsförsäkring</p>
                    <p className="text-sm text-gray-600">Laddat upp {selectedApplication?.appliedAt}</p>
                  </div>
                </div>
                <button className="flex items-center gap-2 px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700">
                  <Eye className="w-4 h-4" />
                  Visa
                </button>
              </div>

              {selectedApplication?.documents.certificates === 'uploaded' ? (
                <div className="flex items-center justify-between p-4 bg-white rounded-lg">
                  <div className="flex items-center gap-3">
                    <FileText className="w-6 h-6 text-blue-600" />
                    <div>
                      <p className="font-semibold">Certifikat & Behörigheter</p>
                      <p className="text-sm text-gray-600">Laddat upp {selectedApplication?.appliedAt}</p>
                    </div>
                  </div>
                  <button className="flex items-center gap-2 px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700">
                    <Eye className="w-4 h-4" />
                    Visa
                  </button>
                </div>
              ) : (
                <div className="flex items-center justify-between p-4 bg-yellow-50 rounded-lg border border-yellow-200">
                  <div className="flex items-center gap-3">
                    <AlertCircle className="w-6 h-6 text-yellow-600" />
                    <div>
                      <p className="font-semibold text-yellow-800">Certifikat saknas</p>
                      <p className="text-sm text-yellow-700">Frivilligt, men rekommenderat</p>
                    </div>
                  </div>
                </div>
              )}
            </div>
          </div>

          {/* Actions */}
          <div className="flex gap-4">
            <button
              onClick={() => {
                alert('Hantverkare godkänd! Email skickas automatiskt.');
                setSelectedApplication(null);
              }}
              className="flex-1 bg-green-600 text-white py-4 rounded-xl font-bold text-lg hover:bg-green-700 transition-colors flex items-center justify-center gap-2"
            >
              <Check className="w-5 h-5" />
              Godkänn
            </button>
            <button
              onClick={() => {
                alert('Ansökan nekad. Sökande får besked via email.');
                setSelectedApplication(null);
              }}
              className="flex-1 bg-red-600 text-white py-4 rounded-xl font-bold text-lg hover:bg-red-700 transition-colors flex items-center justify-center gap-2"
            >
              <X className="w-5 h-5" />
              Neka
            </button>
          </div>
        </div>
      </div>
    </div>
  );

  const renderApplications = () => (
    <div className="p-6 space-y-6">
      <div className="flex justify-between items-center">
        <h1 className="text-3xl font-bold text-gray-800">Väntande ansökningar</h1>
        <span className="bg-yellow-100 text-yellow-800 px-4 py-2 rounded-full font-bold">
          {pendingApplications.length} väntande
        </span>
      </div>

      <div className="space-y-4">
        {pendingApplications.map(app => (
          <div key={app.id} className="bg-white rounded-xl shadow-md p-6 hover:shadow-lg transition-shadow">
            <div className="flex justify-between items-start">
              <div className="flex-1">
                <div className="flex items-center gap-4 mb-4">
                  <div className="w-16 h-16 bg-gradient-to-br from-purple-500 to-pink-600 rounded-full flex items-center justify-center text-white font-bold text-2xl">
                    {app.firstName[0]}{app.lastName[0]}
                  </div>
                  <div>
                    <h3 className="text-xl font-bold text-gray-800">{app.firstName} {app.lastName}</h3>
                    <p className="text-gray-600">{app.companyName}</p>
                    <p className="text-sm text-gray-500">{app.companyType} • {app.orgNumber}</p>
                  </div>
                </div>

                <div className="grid grid-cols-2 md:grid-cols-4 gap-4 mb-4">
                  <div>
                    <p className="text-sm text-gray-600">E-post</p>
                    <p className="font-semibold text-sm">{app.email}</p>
                  </div>
                  <div>
                    <p className="text-sm text-gray-600">Telefon</p>
                    <p className="font-semibold text-sm">{app.phone}</p>
                  </div>
                  <div>
                    <p className="text-sm text-gray-600">Stad</p>
                    <p className="font-semibold text-sm">{app.city}</p>
                  </div>
                  <div>
                    <p className="text-sm text-gray-600">Timpris</p>
                    <p className="font-semibold text-sm text-green-600">{app.hourlyRate} kr</p>
                  </div>
                </div>

                <div className="flex flex-wrap gap-2 mb-4">
                  {app.services.map((service, idx) => (
                    <span key={idx} className="bg-blue-100 text-blue-800 px-3 py-1 rounded-full text-sm font-semibold">
                      {service}
                    </span>
                  ))}
                </div>

                <div className="flex items-center gap-4">
                  <div className="flex items-center gap-2">
                    <div className={`w-3 h-3 rounded-full ${app.documents.fSkatt === 'uploaded' ? 'bg-green-500' : 'bg-red-500'}`} />
                    <span className="text-sm">F-skatt</span>
                  </div>
                  <div className="flex items-center gap-2">
                    <div className={`w-3 h-3 rounded-full ${app.documents.insurance === 'uploaded' ? 'bg-green-500' : 'bg-red-500'}`} />
                    <span className="text-sm">Försäkring</span>
                  </div>
                  <div className="flex items-center gap-2">
                    <div className={`w-3 h-3 rounded-full ${app.documents.certificates === 'uploaded' ? 'bg-green-500' : 'bg-yellow-500'}`} />
                    <span className="text-sm">Certifikat</span>
                  </div>
                </div>
              </div>

              <button
                onClick={() => setSelectedApplication(app)}
                className="bg-purple-600 text-white px-6 py-3 rounded-lg font-bold hover:bg-purple-700 transition-colors"
              >
                Granska
              </button>
            </div>
          </div>
        ))}
      </div>

      {selectedApplication && renderApplicationDetail()}
    </div>
  );

  return (
    <div className="min-h-screen bg-gray-50">
      {/* Header */}
      <div className="bg-white shadow-md">
        <div className="max-w-7xl mx-auto px-6 py-4">
          <div className="flex justify-between items-center">
            <div className="flex items-center gap-3">
              <div className="w-10 h-10 bg-gradient-to-br from-blue-600 to-purple-700 rounded-lg flex items-center justify-center text-white font-bold">
                F
              </div>
              <div>
                <h1 className="text-xl font-bold text-gray-800">FixaMera Admin</h1>
                <p className="text-sm text-gray-600">Administratörspanel</p>
              </div>
            </div>
            <div className="flex items-center gap-4">
              <button className="flex items-center gap-2 px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700">
                <Download className="w-4 h-4" />
                Exportera data
              </button>
              <div className="w-10 h-10 bg-gray-200 rounded-full flex items-center justify-center font-bold text-gray-700">
                A
              </div>
            </div>
          </div>
        </div>
      </div>

      {/* Navigation */}
      <div className="bg-white border-b">
        <div className="max-w-7xl mx-auto px-6">
          <div className="flex gap-8">
            <button
              onClick={() => setActiveTab('dashboard')}
              className={`py-4 px-2 font-semibold border-b-2 transition-colors ${
                activeTab === 'dashboard'
                  ? 'border-blue-600 text-blue-600'
                  : 'border-transparent text-gray-600 hover:text-gray-800'
              }`}
            >
              Dashboard
            </button>
            <button
              onClick={() => setActiveTab('applications')}
              className={`py-4 px-2 font-semibold border-b-2 transition-colors relative ${
                activeTab === 'applications'
                  ? 'border-blue-600 text-blue-600'
                  : 'border-transparent text-gray-600 hover:text-gray-800'
              }`}
            >
              Ansökningar
              <span className="absolute -top-1 -right-2 bg-yellow-500 text-white text-xs font-bold rounded-full w-5 h-5 flex items-center justify-center">
                {stats.pendingApplications}
              </span>
            </button>
          </div>
        </div>
      </div>

      {/* Content */}
      <div className="max-w-7xl mx-auto">
        {activeTab === 'dashboard' && renderDashboard()}
        {activeTab === 'applications' && renderApplications()}
      </div>
    </div>
  );
};

export default AdminPanel;
