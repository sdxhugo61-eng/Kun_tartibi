# Daily Routine Planner - Specification

## Project Overview
- **Project name**: Kun Tartibi (Daily Routine)
- **Type**: Single-page web application
- **Core functionality**: Kunlik vazifalarni rejalashtirish va ularni bajarilishini kuzatish
- **Target users**: O'zbek foydalanuvchilar

## UI/UX Specification

### Layout Structure
- **Header**: Logo va sarlavha
- **Main content**: 
  - Kunlarni tanlash bo'limi
  - Vazifalar ro'yxati
  - Yangi vazifa qo'shish formasi
- **Footer**: Ixtiyoriy

### Responsive Design
- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px

### Color Palette (Tailwind teal theme)
- Primary: `teal-600` (#0d9488)
- Secondary: `teal-700` (#0f766e)
- Background: `teal-50` (#f0fdfa)
- Accent: `teal-500` (#14b8a6)
- Dark: `teal-900` (#134e4a)

### Typography
- Font family: 'Nunito' (Google Fonts)
- Headings: Bold, teal-900
- Body: Regular, teal-800

### Components
1. **Kun tanlash** - Hafta kunlari tugmalari
2. **Vazifa kartasi** - Nomi, vaqt, bajarilgan/pas kiritilgan holat
3. **Forma** - Yangi vazifa qo'shish inputlari
4. **Progress bar** - Kunlik bajarilish foizi
5. **Toast xabar** - Muvaffaqiyatli amaliotlar uchun

## Functionality Specification

### Asosiy xususiyatlar
1. **Kunni tanlash**: Hafta kunlarini tanlash orqali turli kunlar uchun vazifa ro'yxatini ko'rish
2. **Vazifa qo'shish**: Nomi, vaqti va ixtiyoriy izoh bilan
3. **Vazifani bajarildeb/Pas deb belgilash**: Checkbox orqali
4. **Vazifani o'chirish**: O'chirish tugmasi
5. **LocalStorage**: Barcha ma'lumotlar brauzerda saqlanadi
6. **Progress ko'rsatgich**: Kun uchun necha foiz vazifa bajarilgani

### Data Structure
```json
{
  "dushanba": [
    { "id": 1, "title": "Mashq qilish", "time": "06:00", "completed": false },
    { "id": 2, "title": "Kitob o'qish", "time": "20:00", "completed": true }
  ]
}
```

## Acceptance Criteria
- [x] Kunni tanlash ishlaydi
- [x] Yangi vazifa qo'shish mumkin
- [x] Vazifani belgilash/olib tashlash mumkin
- [x] Vazifani o'chirish mumkin
- [x] Ma'lumotlar LocalStorage'da saqlanadi
- [x] Progress ko'rsatgich yangilanadi
- [x] Responsive dizayn ishlaydi
