# Walkthrough - MD Bayzid Ahmed Munaeim Portfolio Website

I have successfully updated and finalized the premium, high-end personal portfolio website for MD Bayzid Ahmed Munaeim. It has been polished to perfectly match the original visual assets and structure requested.

## Final Key Fixes and Adjustments

1. **Contact Portrait Visibility & Layout Fix**:
   - Fixed the contact page portrait cropping and aspect ratio. Stretched the right side column using a 2-column grid (`.contact-info-column`: details list and card side-by-side) so that the portrait card sits at its natural narrow width (~250px) instead of stretching horizontally.
   - Updated the image wrapper height to `220px` to match the almost square aspect ratio of `contact_portrait.png`. This prevents the image from zooming in, ensuring your face and red shirt are completely and clearly visible without any distortion or cropping.

2. **Asset Precision & Cleanliness**:
   - **About Portrait**: Re-cropped to height `318` to completely clear out the top of the stats icons that were appearing at the bottom.
   - **Contact Portrait**: Re-cropped to height `175` to isolate the portrait cleanly and remove the name text from the template card.
   - **Project Graphics**: Shifted the vertical alignment up (`Y=228`, height `155`) to crop the dashboards exactly without capturing any of the bottom tag labels, keeping all icons (OpenAI, Perplexity, etc.) intact.

3. **Personal Information Updates**:
   - Updated the LinkedIn link to **[www.linkedin.com/in/bayzid-ahmed-2b18102a6](https://www.linkedin.com/in/bayzid-ahmed-2b18102a6)** everywhere on the site.
   - Updated the email address to **[abayzid138@gmail.com](mailto:abayzid138@gmail.com)** everywhere on the site.

---

## Deliverables

1. **Website Code Files**:
   - [index.html](file:///C:/Users/WALTON/.gemini/antigravity/scratch/portfolio-bayzid/index.html) - Core structured HTML5 and updated SEO tags.
   - [index.css](file:///C:/Users/WALTON/.gemini/antigravity/scratch/portfolio-bayzid/index.css) - Premium responsive dark theme layout, custom typography, vertical contact card styling, and hover states.
   - [script.js](file:///C:/Users/WALTON/.gemini/antigravity/scratch/portfolio-bayzid/script.js) - Handles tab navigation, projects category filter tabs, mobile hamburger menu, and a contact form submission toast.

2. **Asset Directory**:
   - [images/](file:///C:/Users/WALTON/.gemini/antigravity/scratch/portfolio-bayzid/images) - Final clean graphic crops:
     - [about_portrait.jpg](file:///C:/Users/WALTON/.gemini/antigravity/scratch/portfolio-bayzid/images/about_portrait.jpg) (Navy suit portrait, no footer text/stats bar)
     - [contact_portrait.png](file:///C:/Users/WALTON/.gemini/antigravity/scratch/portfolio-bayzid/images/contact_portrait.png) (Red Portugal shirt portrait, no template card text)
     - [home_portrait.jpg](file:///C:/Users/WALTON/.gemini/antigravity/scratch/portfolio-bayzid/images/home_portrait.jpg) (SEO laptop themed portrait)
     - [project1.png](file:///C:/Users/WALTON/.gemini/antigravity/scratch/portfolio-bayzid/images/project1.png) (E-commerce SEO chart dashboard)
     - [project2.png](file:///C:/Users/WALTON/.gemini/antigravity/scratch/portfolio-bayzid/images/project2.png) (AI brain visibility graphic dashboard)
     - [project3.png](file:///C:/Users/WALTON/.gemini/antigravity/scratch/portfolio-bayzid/images/project3.png) (Business website development mockup dashboard)

3. **ZIP File**:
   - [bayzid_portfolio.zip](file:///C:/Users/WALTON/.gemini/antigravity/brain/5f871898-db4e-4939-b6c0-7097e0240695/bayzid_portfolio.zip) - Contains all compiled production files.

4. **Local Host server**:
   - [server.ps1](file:///C:/Users/WALTON/.gemini/antigravity/scratch/portfolio-bayzid/server.ps1) - Run script to host website.

---

## Hosting and Verification

### 1. Active Web Server
A local server is currently hosted and running on your system! 
You can visit and interact with your new portfolio website here:
> **Local Host Link**: [http://localhost:8081/](http://localhost:8081/)

### 2. Manual Server Execution
If you close the terminal or need to restart the server later:
1. Open PowerShell.
2. Navigate to the project directory:
   ```powershell
   cd C:\Users\WALTON\.gemini\antigravity\scratch\portfolio-bayzid
   ```
3. Run the server script:
   ```powershell
   .\server.ps1
   ```
4. Open [http://localhost:8081/](http://localhost:8081/) in any web browser.
