# Deployment Guide for VideoShare

This guide covers deploying VideoShare to various hosting platforms.

## 🚀 Deployment Options

### 1. Vercel (Recommended)

Vercel is the easiest option since it's made by the Next.js creators.

#### Steps:

1. **Push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/video-sharing-app.git
   git push -u origin main
   ```

2. **Connect to Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Sign up or log in with GitHub
   - Click "New Project"
   - Select your GitHub repository
   - Choose "Next.js" as framework
   - Click "Deploy"

3. **Automatic Deployments**
   - Any push to main branch auto-deploys
   - Vercel provides free HTTPS, CDN, serverless functions

4. **Environment Variables (if needed)**
   - Go to Settings → Environment Variables
   - Add any secrets or configuration

#### Vercel Features:
- ✅ Free tier available
- ✅ Automatic HTTPS
- ✅ Global CDN
- ✅ Automatic deployments
- ✅ Preview environments for PRs

---

### 2. Netlify

Another popular hosting platform with free tier.

#### Steps:

1. **Build locally and deploy**
   ```bash
   npm run build
   ```

2. **Connect to Netlify**
   - Go to [netlify.com](https://netlify.com)
   - Sign up or log in with GitHub
   - Click "New site from Git"
   - Select your repository
   - Build command: `npm run build`
   - Publish directory: `.next`
   - Click "Deploy"

3. **Alternative: Direct upload**
   ```bash
   npm install -g netlify-cli
   npm run build
   netlify deploy --prod --dir=.next
   ```

#### Netlify Features:
- ✅ Free tier available
- ✅ Easy custom domain setup
- ✅ Automatic HTTPS
- ✅ Adequate performance

**Note:** Next.js on Netlify may require additional configuration for optimal SSR support.

---

### 3. Heroku

Budget-friendly option with free tier (limited).

#### Steps:

1. **Create Heroku account**
   - Go to [heroku.com](https://heroku.com)
   - Sign up and create new app

2. **Install Heroku CLI**
   ```bash
   npm install -g heroku
   heroku login
   ```

3. **Create `Procfile` in root directory**
   ```
   web: npm run start
   ```

4. **Deploy**
   ```bash
   git init
   git add .
   git commit -m "Deploy to Heroku"
   heroku create YOUR_APP_NAME
   git push heroku main
   ```

5. **View logs**
   ```bash
   heroku logs --tail
   ```

---

### 4. Docker + Any Server

Containerize for maximum flexibility.

#### Steps:

1. **Create `Dockerfile` in root**
   ```dockerfile
   FROM node:18-alpine

   WORKDIR /app

   COPY package*.json ./
   RUN npm ci

   COPY . .
   RUN npm run build

   EXPOSE 3000

   CMD ["npm", "start"]
   ```

2. **Create `.dockerignore`**
   ```
   node_modules
   .git
   .gitignore
   README.md
   .next
   .env*
   ```

3. **Build image**
   ```bash
   docker build -t video-sharing-app .
   ```

4. **Run locally**
   ```bash
   docker run -p 3000:3000 video-sharing-app
   ```

5. **Deploy to cloud**
   - Push image to Docker Hub or AWS ECR
   - Deploy to AWS ECS, Google Cloud Run, Digital Ocean Apps, etc.

---

### 5. AWS (Amplify or EC2)

#### Using AWS Amplify:

1. **Connect repository**
   - Go to AWS Amplify
   - Click "New App"
   - Select GitHub repository
   - Select default build settings for Next.js

2. **Deploy**
   - Amplify auto-detects Next.js
   - Configure environment variables
   - Click "Save and Deploy"

#### Using EC2:

1. **Launch EC2 instance** (Ubuntu 20.04+)
   - Choose micro or small size
   - Open ports 80, 443, 3000

2. **SSH into server**
   ```bash
   ssh -i your-key.pem ec2-user@your-instance-ip
   ```

3. **Install dependencies**
   ```bash
   curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
   sudo apt-get install -y nodejs
   ```

4. **Clone and setup**
   ```bash
   git clone https://github.com/your-repo/video-sharing-app.git
   cd video-sharing-app
   npm install
   npm run build
   ```

5. **Install PM2 for server management**
   ```bash
   sudo npm install -g pm2
   pm2 start npm --name "video-sharing" -- start
   pm2 save
   pm2 startup
   ```

6. **Setup Nginx reverse proxy**
   ```bash
   sudo apt-get install nginx
   # Configure Nginx to proxy to localhost:3000
   ```

---

### 6. Digital Ocean

Droplets or App Platform for easy deployment.

#### Using App Platform:

1. **Create App**
   - Go to Digital Ocean → App Platform
   - Connect GitHub repository
   - Select "Node.js" as runtime
   - Environment: Production
   - Deploy

#### Using Droplet:

Similar to AWS EC2 but on Digital Ocean infrastructure.

---

## 🔐 Pre-Deployment Checklist

Before deploying to production:

- [ ] **Change Admin Credentials**
  - Edit `app/lib/auth.js`
  - Update username and password
  - Make them strong and unique

- [ ] **Update Branding**
  - Customize app title in `app/layout.js`
  - Update colors if desired
  - Change logo/header content

- [ ] **Review Security**
  - Ensure Google Drive videos have proper sharing settings
  - Test admin login thoroughly
  - Test all CRUD operations (Create, Read, Update, Delete)

- [ ] **Test Functionality**
  - Test on mobile, tablet, desktop
  - Test all filters and navigation
  - Test admin dashboard
  - Test video playback

- [ ] **Optimize Performance**
  - Run `npm run build` to verify no errors
  - Test in production mode locally: `npm run start`
  - Check browser DevTools for performance issues
  - Minimize bundle size if needed

- [ ] **Set Up Monitoring**
  - Enable error tracking (Sentry, etc.)
  - Set up uptime monitoring
  - Monitor server resources

- [ ] **Backup Strategy**
  - Implement localStorage backup system
  - Document how to restore data
  - Regular backups of video list

---

## 🔧 Environment Variables

For production deployments, you might want to add:

Create `.env.local`:
```
NEXT_PUBLIC_APP_NAME=VideoShare
NEXT_PUBLIC_ADMIN_USERNAME=admin
```

Edit `app/lib/auth.js` to use environment variables instead of hardcoded values.

---

## 📊 Monitoring & Maintenance

### Logs
- **Vercel**: Dashboard → Logs
- **Netlify**: Dashboard → Logs
- **Heroku**: `heroku logs --tail`
- **Docker**: `docker logs container-id`

### Performance
- Monitor response times
- Track user behavior
- Check storage usage (localStorage)
- Monitor video access patterns

### Backups
- Regular localStorage exports
- Video metadata backups
- Google Drive verification

---

## 🆘 Troubleshooting

### Videos not loading on production
- Check Google Drive sharing settings
- Verify File IDs are correct
- Check for CORS issues
- Ensure Google Drive links are publicly accessible

### Admin panel not working
- Check sessionStorage is enabled
- Verify credentials are correct
- Clear browser cache
- Check console for errors

### Build fails
- Check Node.js version compatibility
- Ensure all dependencies installed
- Check for port conflicts
- Review error messages carefully

### Performance issues
- Enable Tailwind CSS purge
- Implement image optimization
- Use CDN for static assets
- Monitor bundle size

---

## 📈 Scaling Considerations

For high-traffic deployments:

1. **Database** (if needed later)
   - Migrate from localStorage to Firebase/MongoDB
   - Implement user authentication

2. **Video Optimization**
   - Convert to more formats
   - Use adaptive bitrate streaming
   - Implement caching strategies

3. **Content Delivery**
   - Use CDN for thumbnails
   - Optimize Google Drive link performance
   - Implement lazy loading

4. **Infrastructure**
   - Use load balancers
   - Implement auto-scaling
   - Separate database layer
   - Use Redis for caching

---

## 💰 Cost Estimates

- **Vercel**: $0-20/month (free tier available)
- **Netlify**: $0-19/month (free tier available)
- **Heroku**: $7-50/month
- **AWS EC2**: $4-50/month (t3.micro free for 12 months)
- **Digital Ocean**: $4-6/month (Droplet) or $5-75/month (App Platform)

---

## 📞 Deployment Support

If you encounter issues:
1. Check the official documentation of your hosting platform
2. Review Next.js deployment docs: https://nextjs.org/docs/deployment
3. Check the project README and QUICKSTART guides
4. Review error logs in detail
