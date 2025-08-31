# HTML Template to Strapi-Based React.js Project

This project demonstrates how to convert an old HTML template into a **Strapi CMS + React.js (Vite)** project. It includes examples of fetching data from Strapi using REST API queries, handling collection types, and integrating dynamic content in React components.

---

## Project Scope

- Convert HTML templates to Strapi + React.js.
- Replace old jQuery-based sliders, animations, and effects with modern npm packages.
- Fetch data dynamically from Strapi collections.

---

## Running the Project

### Strapi Backend
```bash
# if you need to install node_modules
npm i
# Start Strapi in development mode
npm run develop
```

### React JS Frontend
```bash
# if you need to install node_modules
npm i
# To run the react js project.
npm run dev
```

## Strapi Queries

### Fetch Home Page Data with Population
```http
http://localhost:1337/api/home-page?populate[0]=Hero_Section.Right_Float_Image&populate[1]=Hero_Section.Side_Left_Arrow_Image&populate[2]=Hero_Section.Slider&populate[3]=About_Section&populate[4]=Choose_Rorho_Ventures.Boxes.Box_Image&populate[5]=Process_Section.Process_Lists&populate[6]=Process_Section.Process_Boxes&populate[7]=Investments.Boxes&populate[8]=Investments.Boxes.Box_Image&populate[9]=Help_Section.Help_Boxes&populate[10]=Testimonials.Client_Reviews.Company_Logo
```

### Header Section Query
```http
http://localhost:1337/api/global?populate[0]=Header_Section.Header_Image
```

### Fetch All Entries of a Collection Type
```http
http://localhost:1337/api/posts-post?populate=*
```

### Fetch Collection Type by ID
```http
http://localhost:1337/api/posts-post/iahi6rtmvidx5go068djzlcq
```

### Fetch Collection Type by Slug
```http
http://localhost:1337/api/posts-post?filters[slug][$eq]=6-features-your-primary-bank-should-have
```

### Fetch Posts by Category
```http
http://localhost:1337/api/posts-post?filters[$and][0][category][name][$eq]=videos

http://localhost:1337/api/posts-post?filters[$and][0][category][name][$eq]=videos&populate=*
```

### Strapi Credentials
```bash
Admin Email: iamshimantadas@gmail.com
Password: shi@RDF23@#$
```