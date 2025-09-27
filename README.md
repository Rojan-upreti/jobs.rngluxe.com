# RNG Luxe Job Portal

A modern job search and application platform for RNG Luxe, featuring a LinkedIn-style interface for job seekers to find and apply for positions.

## Features

### Homepage (`index.html`)
- **Modern Design**: Clean, professional interface with gradient backgrounds
- **Advanced Search**: Filter jobs by title, category, and location
- **Quick Actions**: Separate buttons for "Find Jobs" and "Find Internships"
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Feature Cards**: Highlighting key platform benefits

### Job Listings (`jobs.html`)
- **LinkedIn-Style Interface**: Two-panel layout with job list and details
- **Left Sidebar**: Job listings with filtering capabilities
- **Right Panel**: Detailed job information and application
- **Real-time Filtering**: Filter by title, location, and job type
- **Interactive Selection**: Click jobs to view full details
- **Apply Functionality**: One-click application process

## Technical Features

- **Pure HTML/CSS/JavaScript**: No external dependencies
- **Local Storage**: Persists search parameters between pages
- **Responsive Design**: Mobile-first approach
- **Modern UI**: Clean, professional styling
- **Font Awesome Icons**: Enhanced visual experience
- **Gradient Backgrounds**: Modern design aesthetics

## File Structure

```
rngluxe.subdomain/
├── index.html          # Homepage with search functionality
├── jobs.html           # Job listings with LinkedIn-style interface
├── styles.css          # Global CSS styles
└── README.md           # Project documentation
```

## Usage

1. **Homepage**: Users can search for jobs using the search form or click "Find Jobs"/"Find Internships" buttons
2. **Job Listings**: Users see a filtered list of jobs on the left and can click to view details on the right
3. **Job Details**: Full job description, requirements, and apply button
4. **Application**: Simple application process with confirmation

## Sample Data

The platform includes sample job data for demonstration:
- Software Engineering positions
- Marketing internships
- Product Management roles
- UX Design positions
- Data Science internships

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers

## Customization

- Modify job data in the `jobs` array in `jobs.html`
- Update styling in the `<style>` sections
- Add new job categories and filters
- Integrate with backend API for real job data

## Future Enhancements

- User authentication system
- Resume upload functionality
- Advanced search filters
- Job recommendations
- Company profiles
- Application tracking
- Email notifications
