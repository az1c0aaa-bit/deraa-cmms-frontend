import React, { useState, useEffect } from 'react';
import { CameraIcon, WrenchIcon } from '@heroicons/react/outline';

export default function ClientDashboard({ userId }) {
  const [houseZones, setHouseZones] = useState([]);

  // جلب أقسام المنزل التي تم توليدها تلقائياً للعميل
  useEffect(() => {
    fetch(`/api/locations/user/${userId}`)
      .then(res => res.json())
      .then(data => setHouseZones(data));
  }, []);

  return (
    <div className="min-h-screen bg-gray-50 p-4">
      <header className="mb-6">
        <h1 className="text-2xl font-bold text-gray-800">أهلاً بك، أين توجد المشكلة؟</h1>
        <p className="text-gray-500">اختر القسم لرفع بلاغ صيانة جديد</p>
      </header>

      {/* عرض تفاعلي لأقسام المنزل */}
      <div className="grid grid-cols-2 gap-4">
        {houseZones.map((zone) => (
          <button 
            key={zone.location_id}
            className="p-6 bg-white rounded-xl shadow-sm border border-gray-100 hover:border-blue-500 transition-all flex flex-col items-center"
            onClick={() => openTicketModal(zone.location_id)}
          >
            {/* أيقونة ديناميكية بناءً على نوع القسم */}
            <WrenchIcon className="w-8 h-8 text-blue-600 mb-3" />
            <span className="font-semibold text-gray-700">{zone.location_name}</span>
          </button>
        ))}
      </div>

      {/* زر المسح السريع للباركود كخيار بديل */}
      <div className="mt-8">
        <button className="w-full bg-blue-600 text-white py-4 rounded-xl font-bold flex justify-center items-center gap-2 shadow-lg">
          <CameraIcon className="w-6 h-6" />
          مسح الباركود (QR Code) للمعدة مباشرة
        </button>
      </div>
    </div>
  );
}