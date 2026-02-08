# VideoShare - Professional Video Sharing Platform

A modern, responsive video-sharing website built with Next.js (App Router) that uses Google Drive for video hosting. No traditional database required - all video data is stored locally using browser localStorage.

## 🎯 Features

### For Users
- **YouTube-style Homepage**: Browse videos in a clean, modern grid layout
- **Category Filtering**: Filter videos by categories (Movies, Tutorials, Web Series, Entertainment, Education)
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Google Drive Integration**: Videos stream directly from Google Drive via iframe
- **Dedicated Video Player**: Full-featured video player with embedded Google Drive iframe

### For Administrators
- **Secure Admin Panel**: Login system with username/password authentication
- **Add Videos**: Easily add new videos by providing Google Drive file IDs
- **Edit Videos**: Update video titles, links, categories, and thumbnails
- **Delete Videos**: Remove videos from the catalog
- **Persistent Storage**: All video data saved to browser localStorage

## 🚀 Getting Started

### Prerequisites
- Node.js 16.x or higher
- npm or yarn package manager
- Google Drive account (for hosting videos)

### Installation

1. **Navigate to the project directory:**
```bash
cd video-sharing-app
```

2. **Install dependencies:**
```bash
npm install
```

3. **Run the development server:**
```bash
npm run dev
```

4. **Open in browser:**
Navigate to [http://localhost:3000](http://localhost:3000)

## 📂 Project Structure

```
video-sharing-app/
├── app/
│   ├── admin/              # Admin panel pages
│   │   ├── page.js         # Login page
│   │   ├── layout.js       # Admin layout with auth protection
│   │   └── dashboard/
│   │       └── page.js     # Admin dashboard
│   ├── video/
│   │   └── [id]/
│   │       └── page.js     # Video player page
│   ├── components/         # Reusable React components
│   │   ├── Header.js       # Main header
│   │   ├── Navigation.js   # Category navigation
│   │   ├── VideoCard.js    # Video card component
│   │   ├── AdminHeader.js  # Admin header
│   │   └── VideoForm.js    # Video add/edit form
│   ├── lib/                # Utility functions
│   │   ├── auth.js         # Authentication manager
│   │   ├── videoManager.js # Video data management
│   │   └── constants.js    # App constants
│   ├── page.js             # Homepage
│   ├── layout.js           # Root layout
│   └── globals.css         # Global styles
├── package.json
└── next.config.mjs
```

## 🔐 Admin Features

### Admin Login
- **URL**: `/admin`
- **Default Credentials**:
  - Username: `admin`
  - Password: `admin123`
  - ⚠️ **Change these credentials in production!**

### Admin Dashboard
- **URL**: `/admin/dashboard` (requires login)
- **Features**:
  - View all videos in a list
  - Add new videos with form
  - Edit existing video details
  - Delete videos with confirmation
  - Real-time video list updates

### Adding Videos

To add a video, you need:

1. **Video File ID**: The ID from Google Drive preview link
   - Format: `https://drive.google.com/file/d/FILE_ID/preview`
   - Extract the `FILE_ID` part

2. **Thumbnail Image ID**: The image file ID for the thumbnail
   - Format: `https://drive.google.com/uc?export=view&id=FILE_ID`
   - Can be the same as the Video File ID or a separate image file

3. **Video Title**: A descriptive title for the video

4. **Category**: Select from predefined categories:
   - Movies
   - Tutorials
   - Web Series
   - Entertainment
   - Education

## 📝 Video Data Management

### LocalStorage Structure
Videos are stored in browser localStorage under the key `videos_data`:

```javascript
[
  {
    id: "1",
    title: "Video Title",
    driveFileId: "GOOGLE_DRIVE_FILE_ID",
    driveThumbId: "GOOGLE_DRIVE_THUMB_ID",
    category: "Tutorials",
    createdAt: "2024-02-08T12:34:56.000Z"
  }
]
```

### Data Persistence
- Data persists across browser sessions
- Clear browser localStorage to reset all videos
- No backend server required

## 🎨 Technology Stack

- **Framework**: Next.js 16.1+ with App Router
- **Styling**: Tailwind CSS
- **Language**: JavaScript
- **Storage**: Browser localStorage
- **Video Hosting**: Google Drive (iframe embedding)
- **State Management**: React Hooks (useState, useEffect)
- **Routing**: Next.js dynamic routes

## 🔧 Configuration

### Changing Admin Credentials

Edit `app/lib/auth.js`:

```javascript
export const AuthManager = {
  login(username, password) {
    if (username === 'admin' && password === 'admin123') {  // Change these
      // ...
    }
  }
};
```

### Adding New Categories

Edit `app/lib/constants.js`:

```javascript
export const VIDEO_CATEGORIES = [
  'All',
  'Movies',
  'Tutorials',
  'Web Series',
  'Entertainment',
  'Education',
  'Your New Category'  // Add here
];
```

## 📱 Responsive Design

The application is fully responsive:
- **Mobile**: Single column grid, optimized touch targets
- **Tablet**: 2-column grid, readable text sizes
- **Desktop**: 3-4 column grid, full feature utilization

## 🌐 Deploying Google Drive Videos

### Steps to Share Videos:

1. **Upload to Google Drive**:
   - Create a folder for your videos
   - Upload MP4, WebM, or other supported formats

2. **Get File ID**:
   - Right-click video → Share
   - Get the sharable link: `https://drive.google.com/file/d/FILE_ID/view`
   - Extract the `FILE_ID`

3. **Make Public** (if needed):
   - Share settings → Change to "Anyone with the link"
   - Or keep private for restricted viewing

4. **Add to VideoShare**:
   - Go to Admin Dashboard
   - Click "Add Video"
   - Paste the File ID
   - Add thumbnail and details
   - Save

## 🚀 Production Build

To create a production build:

```bash
npm run build
npm run start
```

## 🐛 Troubleshooting

### Videos Not Showing
- Ensure Google Drive files are publicly accessible or shareable
- Check File IDs are copied correctly
- Clear browser cache and localStorage if needed

### Admin Login Not Working
- Check that sessionStorage is enabled in browser
- Clear browser cookies and session data
- Verify credentials match those configured

### Styling Issues
- Ensure Tailwind CSS is properly installed
- Run `npm run dev` to rebuild the project
- Clear `.next` folder and rebuild

## 📦 Build & Deployment

### Building
```bash
npm run build
```

### Starting Production Server
```bash
npm start
```

### Deployment Options
- **Vercel**: Recommended for Next.js (easiest option)
- **Netlify**: With manual build configuration
- **Docker**: Containerize for any hosting
- **Heroku**: Deploy using buildpacks

## 📄 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

## 📚 Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Google Drive API](https://developers.google.com/drive)
- [React Documentation](https://react.dev)

---

**Built with ❤️ using Next.js and Google Drive Integration**
