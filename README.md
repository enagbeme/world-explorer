# World Explorer - Static Website on AWS S3 + CloudFront

A visually rich, interactive travel website hosted entirely on AWS using S3 static website hosting and distributed globally via CloudFront CDN.

## Architecture

```
                    ┌─────────────────────┐
                    │   Amazon CloudFront  │
 User (Browser) ──▶│   CDN Distribution   │──▶ S3 Bucket (Static Website)
                    │  400+ Edge Locations │    us-east-2
                    └─────────────────────┘
```

## AWS Services Used

| Service | Purpose |
|---------|---------|
| **Amazon S3** | Hosts all static files (HTML, CSS, JS) with static website hosting enabled |
| **Amazon CloudFront** | CDN that caches content at edge locations worldwide for low-latency delivery |

## Key Concepts Demonstrated

### S3 Static Website Hosting
- Configured S3 bucket for static website hosting with `index.html` as the default document
- Set up custom error page (`404.html`) for handling missing routes
- Understood the critical difference between S3 **website endpoints** (HTTP, serves index.html) and **REST endpoints** (HTTPS, returns XML errors)

### CloudFront CDN Distribution
- Created a CloudFront distribution with the S3 website endpoint as the origin
- Used "Other" origin type (not "Amazon S3" type) to point to the website endpoint — this avoids OAC/REST endpoint issues
- Configured Default Root Object as `index.html`
- Leveraged edge caching for global performance (sub-100ms load times)

### Troubleshooting
- **504 Gateway Timeout**: Initially created origin with "Amazon S3" type which uses OAC/REST endpoint. Fixed by creating a new origin with "Other" type pointing to the S3 website endpoint
- **Missing Default Root Object**: CloudFront was not serving `index.html` at the root URL. Fixed by setting Default Root Object in distribution settings

## Project Structure

```
world-explorer/
├── index.html          # Main landing page with destinations
├── css/
│   └── style.css       # Styles with animations, responsive design
├── js/
│   └── main.js         # Preloader, custom cursor, particles, scroll effects
├── pages/
│   ├── about.html      # About page with team and mission
│   └── contact.html    # Contact form with animated submit
└── 404.html            # Custom error page
```

## Features
- Animated preloader and custom cursor effects
- Particle background animations
- Scroll-reveal content sections
- Mobile-responsive with hamburger menu
- Custom 404 error page
- Multi-page navigation (Home, About, Contact)

## How to Deploy

1. **Create an S3 bucket** with static website hosting enabled
2. **Upload all files** to the bucket
3. **Set bucket policy** to allow public read access
4. **Create a CloudFront distribution** with the S3 website endpoint as the origin (use "Other" origin type)
5. **Set Default Root Object** to `index.html`
6. Access your site via the CloudFront domain URL

## What I Learned
- S3 static website hosting configuration and bucket policies
- The difference between S3 website endpoints and REST endpoints (critical for CloudFront)
- CloudFront origin configuration, cache behavior, and distribution settings
- Custom error page handling with S3 and CloudFront
- DNS-style bucket naming for website hosting

## Built With
- HTML5, CSS3, JavaScript (vanilla)
- AWS S3, AWS CloudFront
