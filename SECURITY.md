# Security Configuration Guide

## Mixed Content Prevention

This document outlines the security measures implemented to prevent mixed content warnings and ensure all resources are loaded securely over HTTPS.

## Current Security Measures

### 1. **Content Security Policy (CSP)**
   - **upgrade-insecure-requests**: Automatically upgrades HTTP requests to HTTPS
   - **default-src 'self' https:**: Only allows resources from same origin or HTTPS
   - **Location**: `public/index.html` (meta tag)

### 2. **Security Headers**
   - **X-Content-Type-Options**: Prevents MIME type sniffing
   - **X-Frame-Options**: Prevents clickjacking attacks
   - **X-XSS-Protection**: Enables browser XSS protection
   - **Referrer-Policy**: Controls referrer information
   - **Strict-Transport-Security (HSTS)**: Forces HTTPS for all future requests

### 3. **Resource Loading**
   ✅ All images loaded from local assets (`src/assets/`)
   ✅ Google Fonts loaded via HTTPS
   ✅ No external HTTP resources
   ✅ SVG xmlns attributes (not actual HTTP requests)
   ✅ All links are relative or HTTPS

## Deployment Configurations

### For Netlify/Vercel Deployment

The `public/_headers` file contains:
- Content Security Policy
- HTTPS enforcement headers
- Security headers for all routes

**Deployment**: Automatically applied when deployed to Netlify or Vercel.

### For Traditional Hosting (Apache)

The `public/.htaccess` file contains:
- HTTPS redirect rules
- React Router configuration
- Security headers
- Compression settings

**Deployment**: 
1. Ensure `mod_rewrite` and `mod_headers` are enabled
2. Upload the `.htaccess` file with your build folder

### For Nginx

Create `/etc/nginx/sites-available/serenity-webcrafts` with:

```nginx
server {
    listen 80;
    server_name serenity-webcrafts.com.au www.serenity-webcrafts.com.au;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name serenity-webcrafts.com.au www.serenity-webcrafts.com.au;
    
    # SSL Configuration
    ssl_certificate /path/to/certificate.crt;
    ssl_certificate_key /path/to/private.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    
    root /var/www/serenity-webcrafts/build;
    index index.html;
    
    # Security Headers
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
    add_header Content-Security-Policy "upgrade-insecure-requests" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    
    # React Router configuration
    location / {
        try_files $uri $uri/ /index.html;
    }
    
    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

## SSL Certificate Setup

### For Production Deployment

1. **Free SSL with Let's Encrypt** (Recommended):
   ```bash
   # Install Certbot
   sudo apt-get update
   sudo apt-get install certbot python3-certbot-nginx
   
   # Generate certificate
   sudo certbot --nginx -d serenity-webcrafts.com.au -d www.serenity-webcrafts.com.au
   
   # Auto-renewal (already set up by certbot)
   sudo certbot renew --dry-run
   ```

2. **For Netlify/Vercel**:
   - SSL is automatically provisioned and renewed
   - No manual configuration needed

3. **For Traditional Hosting**:
   - Upload SSL certificate files to server
   - Configure in Apache/Nginx
   - Set up auto-renewal

## Verification Checklist

After deployment, verify the following:

### ✅ Browser Checks
- [ ] Green padlock icon appears in address bar
- [ ] No "Not Secure" warnings
- [ ] No mixed content warnings in console
- [ ] Certificate is valid and trusted

### ✅ Online Tools
1. **SSL Labs Test**: https://www.ssllabs.com/ssltest/
   - Should get A+ rating
   
2. **Security Headers Check**: https://securityheaders.com/
   - Should get A rating
   
3. **Mixed Content Finder**: https://www.jitbit.com/sslcheck/
   - Should show no HTTP resources

### ✅ Browser Console
Open DevTools Console (F12) and check:
```
No errors about:
- Mixed Content
- Blocked loading mixed content
- Insecure resources
```

## Common Issues & Solutions

### Issue: "Not Secure" Warning Despite SSL Certificate

**Causes:**
1. Mixed content (HTTP resources on HTTPS page)
2. Expired SSL certificate
3. Certificate chain issues
4. Wrong domain in certificate

**Solutions:**
1. ✅ Check browser console for mixed content warnings
2. ✅ Verify all resources use HTTPS or relative URLs
3. ✅ Check certificate expiration date
4. ✅ Ensure certificate matches domain name
5. ✅ Check intermediate certificates are installed

### Issue: Some Resources Still Load Over HTTP

**Solution:**
The `upgrade-insecure-requests` CSP directive automatically upgrades HTTP to HTTPS. If issues persist:

1. Search codebase for hardcoded HTTP URLs:
   ```bash
   grep -r "http://" src/
   ```

2. Replace with HTTPS or relative URLs

3. For external resources, ensure provider supports HTTPS

## Code Review Checklist

When adding new features, ensure:

- [ ] No hardcoded HTTP URLs
- [ ] External resources use HTTPS
- [ ] Images loaded from assets or CDN with HTTPS
- [ ] API calls use HTTPS endpoints
- [ ] Forms don't submit to HTTP URLs
- [ ] iframes (if any) use HTTPS sources

## Environment Variables

For API endpoints and external services:

```env
# .env.production
REACT_APP_API_URL=https://api.serenity-webcrafts.com.au
REACT_APP_CDN_URL=https://cdn.serenity-webcrafts.com.au
```

Always use HTTPS URLs in production environment variables.

## Monitoring

Set up monitoring to detect mixed content issues:

1. **Google Search Console**: Monitors security issues
2. **Browser Error Tracking**: Use Sentry or similar
3. **SSL Certificate Monitoring**: Set up expiration alerts

## Contact

For security concerns or questions:
- Email: security@serenity-webcrafts.com.au
- Create an issue in the GitHub repository

---

**Last Updated**: January 23, 2026  
**Next Review**: Quarterly or when adding new external resources
