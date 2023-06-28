Drumroll Music is a feature-rich music streaming platform that uses modern, scalable technologies to deliver a smooth and personalized music streaming experience. This application leverages **Next.js** for building server-side rendered web applications, **Supabase** for real-time databases, authentication and authorization, and storage services, and **PostgreSQL** as a powerful, open-source object-relational database system. 

This comprehensive guide will walk you through the process of deploying your own instance of the Drumroll Music application, focusing on setting up and configuring these essential services.

# **Requirements**
The following are necessary to successfully run the project:
* **Node.js**: v18.0.0 or higher
* **NPM**: v7.0.0 or higher

# **Local Project Environment**

## Step 1: **Clone the project locally**

To clone the project repository to your local machine, open a terminal and run:

```sh
git clone https://github.com/mbeps/drumroll-music.git
```

## Step 2: **Install dependencies**

1. Navigate to the root directory of the project:

```sh
cd drumroll-music
```

2. Use NPM to install the project dependencies:

```sh
npm install
```

## Step 3: **Set up environment variables**

You will need to set up your environment variables to run the application. Here's a step-by-step guide on how to obtain each one:

### Step 3.1: **Set up Supabase**

To get the `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, and `SUPABASE_REFERENCE_ID`:

1. Log in to your Supabase account.
2. Navigate to your project's settings.
3. In the API section, copy your project's URL, public anonymous key, and service role key.
4. The `SUPABASE_REFERENCE_ID` is a reference ID used for specific tasks within your project, such as referencing tables or rows. Depending on how you've set up your Supabase project, you may need to generate or define this ID yourself.

After obtaining these variables, open a terminal in the root directory of your project and create a `.env.local` file:

```sh
touch .env.local
```

Open the `.env.local` file and add the variables you obtained:

```sh
NEXT_PUBLIC_SUPABASE_URL=<your-supabase-url>
NEXT_PUBLIC_SUPABASE_ANON_KEY=<your-supabase-anon-key>
SUPABASE_SERVICE_ROLE_KEY=<your-supabase-service-role-key>
SUPABASE_REFERENCE_ID=<your-supabase-reference-id>
```

### Step 3.2: **Set up Supabase Storage**

This app requires two storage buckets for images and songs. To set these up:

1. Log into your Supabase account and navigate to the "Storage" section.
2. Click on "New bucket" and enter the bucket name as 'images' or 'songs', and submit the form.
3. Repeat for the second bucket.
4. Set up bucket policies to allow insert, update, and delete operations for all authenticated users. This can be done under the 'Policies' tab in the bucket details section.

## Step 4: **Run SQL queries**

Run the necessary SQL scripts included in the `database` folder in your Supabase project. 

To do this, navigate to the 'SQL' section in your Supabase dashboard. Copy each query from

 your local files and run them one by one in the Supabase SQL editor. This will set up the necessary tables and relations for the application.

## Step 5: **Run the Drumroll Music application**

1. With your environment variables set up, you can now run the application. In the root directory of your project, use the following command:

```sh
npm run dev
```

2. The application should now be running at `http://localhost:3000`.

Ensure that you have filled in all the necessary details in the `.env.local` file. Without these, the application will not work as expected.