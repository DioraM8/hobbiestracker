import React, { useState, useEffect } from ‘react’;
import { Plus, Trash2, Star, Clock, Calendar, Edit2, Save, X } from ‘lucide-react’;

const HobbyTracker = () => {
const [activeTab, setActiveTab] = useState(‘movies’);
const [entries, setEntries] = useState({});
const [editingId, setEditingId] = useState(null);

// Load data on mount
useEffect(() => {
const saved = localStorage.getItem(‘hobbyTrackerData’);
if (saved) {
setEntries(JSON.parse(saved));
}
}, []);

// Save data whenever entries change
useEffect(() => {
localStorage.setItem(‘hobbyTrackerData’, JSON.stringify(entries));
}, [entries]);

const hobbies = {
movies: { name: ‘Movies’, fields: [‘title’, ‘rating’, ‘review’], icon: ‘🎬’ },
music: { name: ‘Music’, fields: [‘genre’, ‘artist’, ‘rating’], icon: ‘🎵’ },
youtube: { name: ‘YouTube’, fields: [‘videoType’, ‘creator’, ‘notes’], icon: ‘📺’ },
languages: { name: ‘Languages’, fields: [‘language’, ‘difficulty’, ‘notes’], icon: ‘🌍’ },
baking: { name: ‘Baking’, fields: [‘recipeName’, ‘rating’, ‘recipe’], icon: ‘🧁’ },
cooking: { name: ‘Cooking’, fields: [‘dishName’, ‘country’, ‘rating’, ‘recipe’], icon: ‘🍳’ },
other: { name: ‘Other Hobbies’, fields: [‘activityName’, ‘notes’], icon: ‘✨’ }
};

const addEntry = (hobby) => {
const newEntry = {
id: Date.now(),
date: new Date().toISOString().split(‘T’)[0],
time: ‘’,
…Object.fromEntries(hobbies[hobby].fields.map(f => [f, ‘’]))
};

```
setEntries(prev => ({
  ...prev,
  [hobby]: [...(prev[hobby] || []), newEntry]
}));
setEditingId(newEntry.id);
```

};

const updateEntry = (hobby, id, field, value) => {
setEntries(prev => ({
…prev,
[hobby]: prev[hobby].map(e => e.id === id ? { …e, [field]: value } : e)
}));
};

const deleteEntry = (hobby, id) => {
setEntries(prev => ({
…prev,
[hobby]: prev[hobby].filter(e => e.id !== id)
}));
};

const StarRating = ({ rating, onChange, readonly = false }) => {
return (
<div className="flex gap-1">
{[1, 2, 3, 4, 5].map(star => (
<Star
key={star}
size={20}
className={`cursor-pointer transition-all ${star <= rating ? 'fill-amber-400 text-amber-400' : 'text-stone-300'}`}
onClick={() => !readonly && onChange(star)}
/>
))}
</div>
);
};

const renderField = (hobby, entry, field, isEditing) => {
const value = entry[field] || ‘’;

```
if (field === 'rating' || field === 'difficulty') {
  return (
    <StarRating 
      rating={value} 
      onChange={(val) => updateEntry(hobby, entry.id, field, val)}
      readonly={!isEditing}
    />
  );
}

if (field === 'review' || field === 'recipe' || field === 'notes') {
  return isEditing ? (
    <textarea
      value={value}
      onChange={(e) => updateEntry(hobby, entry.id, field, e.target.value)}
      className="w-full px-4 py-3 bg-white border-2 border-stone-200 rounded-xl focus:ring-2 focus:ring-rose-300 focus:border-rose-300 outline-none transition-all"
      rows={3}
      placeholder={`Enter ${field}...`}
    />
  ) : (
    <p className="text-stone-700 whitespace-pre-wrap leading-relaxed">{value || '-'}</p>
  );
}

return isEditing ? (
  <input
    type="text"
    value={value}
    onChange={(e) => updateEntry(hobby, entry.id, field, e.target.value)}
    className="w-full px-4 py-3 bg-white border-2 border-stone-200 rounded-xl focus:ring-2 focus:ring-rose-300 focus:border-rose-300 outline-none transition-all"
    placeholder={`Enter ${field}...`}
  />
) : (
  <p className="text-stone-700">{value || '-'}</p>
);
```

};

const EntryCard = ({ hobby, entry }) => {
const isEditing = editingId === entry.id;
const hobbyConfig = hobbies[hobby];

```
return (
  <div className="bg-white p-6 rounded-2xl shadow-sm border-2 border-stone-200 mb-4 hover:shadow-md transition-all">
    <div className="flex justify-between items-start mb-4">
      <div className="flex gap-4 text-sm text-stone-600">
        <div className="flex items-center gap-2 bg-seashell px-3 py-1.5 rounded-full">
          <Calendar size={16} />
          {isEditing ? (
            <input
              type="date"
              value={entry.date}
              onChange={(e) => updateEntry(hobby, entry.id, 'date', e.target.value)}
              className="px-2 py-1 bg-white border-2 border-stone-200 rounded-lg focus:ring-2 focus:ring-rose-300 outline-none"
            />
          ) : (
            <span>{entry.date}</span>
          )}
        </div>
        <div className="flex items-center gap-2 bg-seashell px-3 py-1.5 rounded-full">
          <Clock size={16} />
          {isEditing ? (
            <input
              type="text"
              value={entry.time}
              onChange={(e) => updateEntry(hobby, entry.id, 'time', e.target.value)}
              placeholder="e.g., 2h 30m"
              className="px-2 py-1 bg-white border-2 border-stone-200 rounded-lg focus:ring-2 focus:ring-rose-300 outline-none w-24"
            />
          ) : (
            <span>{entry.time || 'Not set'}</span>
          )}
        </div>
      </div>
      <div className="flex gap-2">
        {isEditing ? (
          <>
            <button
              onClick={() => setEditingId(null)}
              className="p-2 text-emerald-600 hover:bg-emerald-50 rounded-full transition-all"
            >
              <Save size={18} />
            </button>
            <button
              onClick={() => {
                setEditingId(null);
                deleteEntry(hobby, entry.id);
              }}
              className="p-2 text-rose-600 hover:bg-rose-50 rounded-full transition-all"
            >
              <X size={18} />
            </button>
          </>
        ) : (
          <>
            <button
              onClick={() => setEditingId(entry.id)}
              className="p-2 text-stone-600 hover:bg-stone-100 rounded-full transition-all"
            >
              <Edit2 size={18} />
            </button>
            <button
              onClick={() => deleteEntry(hobby, entry.id)}
              className="p-2 text-rose-600 hover:bg-rose-50 rounded-full transition-all"
            >
              <Trash2 size={18} />
            </button>
          </>
        )}
      </div>
    </div>

    <div className="space-y-4">
      {hobbyConfig.fields.map(field => (
        <div key={field}>
          <label className="block text-sm font-semibold text-stone-800 mb-2 capitalize">
            {field.replace(/([A-Z])/g, ' $1').trim()}
          </label>
          {renderField(hobby, entry, field, isEditing)}
        </div>
      ))}
    </div>
  </div>
);
```

};

const currentEntries = entries[activeTab] || [];

return (
<div className="min-h-screen bg-gradient-to-br from-seashell via-white to-stone-100 p-6">
<style>{`.bg-seashell { background-color: #FFF5EE; }`}</style>
<div className="max-w-4xl mx-auto">
<div className="text-center mb-8">
<h1 className=“text-4xl font-bold text-stone-800 mb-2” style={{fontFamily: ‘Georgia, serif’}}>
My Hobby Journal
</h1>
<p className="text-stone-600">Track your passions, one moment at a time</p>
</div>

```
    {/* Tabs */}
    <div className="bg-white rounded-2xl shadow-sm border-2 border-stone-200 mb-6 overflow-hidden">
      <div className="flex overflow-x-auto">
        {Object.entries(hobbies).map(([key, { name, icon }]) => (
          <button
            key={key}
            onClick={() => setActiveTab(key)}
            className={`px-6 py-4 font-medium whitespace-nowrap transition-all flex items-center gap-2 ${
              activeTab === key
                ? 'bg-gradient-to-r from-rose-100 to-amber-50 text-stone-800 border-b-4 border-rose-400'
                : 'text-stone-600 hover:bg-seashell'
            }`}
          >
            <span className="text-xl">{icon}</span>
            {name}
          </button>
        ))}
      </div>
    </div>

    {/* Add Entry Button */}
    <button
      onClick={() => addEntry(activeTab)}
      className="w-full bg-gradient-to-r from-rose-400 to-amber-400 text-white py-4 rounded-2xl font-semibold hover:from-rose-500 hover:to-amber-500 transition-all shadow-md hover:shadow-lg flex items-center justify-center gap-2 mb-6"
    >
      <Plus size={20} />
      Add {hobbies[activeTab].name} Entry
    </button>

    {/* Entries */}
    <div>
      {currentEntries.length === 0 ? (
        <div className="text-center py-16 bg-white rounded-2xl border-2 border-dashed border-stone-300">
          <span className="text-6xl mb-4 block">{hobbies[activeTab].icon}</span>
          <p className="text-stone-500 text-lg">No entries yet</p>
          <p className="text-stone-400 text-sm mt-2">Start tracking your {hobbies[activeTab].name.toLowerCase()}!</p>
        </div>
      ) : (
        <div>
          {currentEntries.map(entry => (
            <EntryCard key={entry.id} hobby={activeTab} entry={entry} />
          ))}
        </div>
      )}
    </div>
  </div>
</div>
```

);
};

export default HobbyTracker;