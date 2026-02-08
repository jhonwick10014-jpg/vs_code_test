# VideoShare - Quick Start Guide

## 🎬 For Users - Watching Videos

### Homepage
1. Open [http://localhost:3000](http://localhost:3000)
2. Browse videos in the grid layout
3. Click on any video to watch it
4. Use category filters at the top to browse by type

### Categories Available
- **All**: View all videos
- **Movies**: Feature films and shorts
- **Tutorials**: Educational content and how-to guides
- **Web Series**: Binge-worthy series
- **Entertainment**: Entertainment and fun videos
- **Education**: Online courses and educational materials

### Playing a Video
1. Click on a video thumbnail
2. The video player will open on a dedicated page
3. Google Drive video controls are available in the player
4. Go back to home using the "Back to Videos" button

---

## 👨‍💼 For Admins - Managing Videos

### Accessing Admin Panel

1. **Go to Admin Login Page**
   - Navigate to [http://localhost:3000/admin](http://localhost:3000/admin)

2. **Login with demo credentials:**
   - Username: `admin`
   - Password: `admin123`
   - ⚠️ **Important**: Change these in production!

3. **Access Dashboard**
   - After login, you'll be redirected to `/admin/dashboard`

### Adding a New Video

1. **Click "Add Video" button**
   - On the dashboard, click the red "Add Video" button

2. **Fill in the form:**
   - **Video Title**: Name of your video (e.g., "How to Learn JavaScript")
   - **Google Drive File ID**: Get this from the Google Drive preview link
   - **Google Drive Thumbnail ID**: Image ID for the thumbnail
   - **Category**: Select the appropriate category

3. **Get Google Drive File IDs**

   **For Video File:**
   - Share your video on Google Drive
   - Get the sharable link: `https://drive.google.com/file/d/1xZx9xxx_xxxxx/view`
   - The ID is the part between `/d/` and `/view` → `1xZx9xxx_xxxxx`
   - Use this in the preview link: `https://drive.google.com/file/d/1xZx9xxx_xxxxx/preview`

   **For Thumbnail:**
   - Upload an image to Google Drive (or use a screenshot)
   - Get the sharable link: `https://drive.google.com/file/d/1yYy9yyy_yyyyy/view`
   - The thumbnail ID is: `1yYy9yyy_yyyyy`
   - Can often be the same as the Video File ID

4. **Submit the form**
   - Click "Add Video" button
   - You'll see a success message
   - The video will appear on the homepage and in admin list

### Editing a Video

1. **Find the video in the list**
   - Videos are displayed in a table format on the dashboard

2. **Click "Edit" button**
   - The form will populate with existing video details
   - You can modify any field

3. **Update and save**
   - Make your changes
   - Click "Update Video" to save
   - Changes reflect immediately

4. **Cancel editing**
   - Click "Cancel" to discard changes

### Deleting a Video

1. **Find the video in the list**
2. **Click "Delete" button**
3. **Confirm deletion**
   - A confirmation dialog will appear
   - Click "OK" to permanently remove the video
4. **Video is gone**
   - It will be removed from the homepage and database

### Managing Videos - List View

The admin dashboard shows:
- **Video Title**: The name of the video
- **Category**: Which category it belongs to
- **File ID**: The Google Drive ID (for reference)
- **Edit & Delete buttons**: To manage each video

---

## 🔒 Security Notes

### Credentials
- **Change default admin credentials** before deploying
- Edit `app/lib/auth.js` to change username/password
- Use strong, unique credentials in production

### Data Storage
- All data is stored in browser localStorage
- **Not encrypted** - don't store sensitive information
- Clear browser data to reset the application
- Backup your videos by exporting localStorage if needed

### Google Drive Access
- Make sure videos are properly shared/public if needed
- Private videos won't display if not setting proper permissions
- Use Google Drive share settings to control access

### Session Management
- Admin sessions are stored in sessionStorage
- Sessions clear when the browser is closed
- For deployment, implement additional security measures

---

## 💡 Tips & Tricks

### Testing with Demo Data
The app comes with 2 sample videos:
1. "Introduction to Web Development" (Tutorials)
2. "Amazing Documentary" (Movies)

Use these to test the interface before adding your own.

### Keyboard Shortcuts
- ESC key: Go back (on some browsers)
- Click thumbnail: Play video
- Scroll: Navigate through videos

### Organizing Categories
- Create a consistent naming scheme
- Use category filters to keep content organized
- Consider user browsing experience

### Video Quality Tips
- Upload videos in common formats (MP4, WebM, Ogg)
- Provide good resolution thumbnails (e.g., 1280x720)
- Use descriptive titles for better discoverability
- Add videos to appropriate categories

---

## ❓ Common Questions

### Q: Can I embed external video links instead of Google Drive?
**A:** The current implementation uses Google Drive iframes. You can modify the code in `app/components/VideoCard.js` to support other sources.

### Q: How do I backup my videos list?
**A:** Your data is in browser localStorage. You can export it using browser DevTools or implement an export feature.

### Q: Can I add more categories?
**A:** Yes! Edit `app/lib/constants.js` and add categories to the `VIDEO_CATEGORIES` array.

### Q: How do I reset all data?
**A:** Open browser DevTools → Storage → Clear localStorage, or use Clear Browsing Data.

### Q: Can non-admins add videos?
**A:** The current setup restricts adding/editing to admins only. Users can only view and filter videos.

### Q: Is there a database backend?
**A:** No! This app is 100% client-side with local storage. Perfect for small deployments or private use.

---

## 🔧 Customization

### Add More Categories
Edit `app/lib/constants.js`:
```javascript
export const VIDEO_CATEGORIES = [
  'All',
  'Movies',
  'Tutorials',
  'Web Series',
  'Entertainment',
  'Education',
  'My Custom Category'
];
```

### Change Admin Credentials
Edit `app/lib/auth.js`:
```javascript
if (username === 'newadmin' && password === 'newpassword123') {
  // ...
}
```

### Modify Colors & Branding
Edit `app/globals.css` and component files to change:
- Primary color (red → your brand color)
- Logo/branding
- UI styling

---

## 📞 Support

For issues or questions:
1. Check the main [README.md](./README.md)
2. Review the code comments in component files
3. Check browser console for error messages
4. Clear cache and localStorage if experiencing issues
