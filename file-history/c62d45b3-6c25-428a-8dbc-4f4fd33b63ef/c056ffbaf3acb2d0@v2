# Plan: Fix Cover Image Picker Issues

## Context

CoverImagePicker popup có 3 issues cần fix:
1. Backdrop/modal chỉ che nửa trái (`lg:right-[326px]`) → popup phải che toàn bộ màn hình
2. Mobile preview bị lớp mờ (backdrop z-50) che phủ → preview phải nổi sáng cùng popup
3. Chọn background trong picker không update preview → stale closure trong `handleSelect`

---

## Files cần modify

### 1. `src/features/events/components/cover-image-picker/cover-image-picker.tsx`

**Lines 177-185** — Backdrop và modal wrapper:
```tsx
// TRƯỚC (sai):
<motion.div className="absolute inset-0 lg:right-[326px]" ... />
<div className="absolute inset-0 lg:right-[326px] flex ...">

// SAU (đúng):
<motion.div className="absolute inset-0" ... />
<div className="absolute inset-0 flex ...">
```
→ Bỏ `lg:right-[326px]` để backdrop che toàn bộ màn hình.

**Lines 103-113** — `handleSelect` stale closure:
```tsx
// TRƯỚC (stale closure):
const handleSelect = (url: string) => {
  if (activeTab === 'landing') {
    onLandingChange(url);
  } else {
    if (backgroundImages.includes(url)) {
      onBackgroundsChange(backgroundImages.filter(u => u !== url));
    } else {
      onBackgroundsChange([...backgroundImages, url]);
    }
  }
};

// SAU (useCallback với deps đúng):
const handleSelect = React.useCallback((url: string) => {
  if (activeTab === 'landing') {
    onLandingChange(url);
  } else {
    if (backgroundImages.includes(url)) {
      onBackgroundsChange(backgroundImages.filter(u => u !== url));
    } else {
      onBackgroundsChange([...backgroundImages, url]);
    }
  }
}, [activeTab, backgroundImages, onLandingChange, onBackgroundsChange]);
```

**Line 84** — upload handler cũng có stale closure tương tự:
```tsx
// SAU (thêm backgroundImages vào deps):
}, [onUpload, activeTab, backgroundImages, onLandingChange, onBackgroundsChange]);
```

### 2. `src/features/events/pages/host/EventNewPage.tsx`

**Line 490** — MobilePreview wrapper:
```tsx
// TRƯỚC:
<div className="origin-top flex justify-end pr-2 mt-2">

// SAU:
<div className="origin-top flex justify-end pr-2 mt-2 z-40">
```
→ Thêm `z-40` để MobilePreview nổi trên backdrop z-50 của picker.

---

## Verification

1. Mở EventNewPage → bấm chọn ảnh bìa → popup hiện che toàn bộ màn hình (không còn lộ phần bên phải)
2. Mobile preview vẫn sáng nổi (không bị mờ) cùng popup
3. Không còn cột trắng ngoài cùng
4. Chọn occasion → mặt sau hiện → mở picker → chọn background tab → chọn 1 ảnh → mặt sau preview update ngay lập tức