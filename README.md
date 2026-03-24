2. Create the Deployment Folder
Create a new directory for the project and move into it:

bash
mkdir darkweb-monitor && cd darkweb-monitor
3. Create the configuration files
You need two files in this folder:

A. docker-compose.yml
Copy the content from the 
remote-docker-compose.yml
 artifact I just created and save it as docker-compose.yml.

IMPORTANT

Make sure to replace yourusername with your actual Docker Hub username in that file.

B. .env
Create a .env file in the same folder to store your secrets:

bash
# .env
JWT_SECRET=some_random_secret_string
NEXTAUTH_SECRET=another_random_secret_string
GOOGLE_API_KEY=your_gemini_api_key_here
PUBLIC_IP=localhost
4. Start the system
Now, just run:

bash
sudo docker-compose up -d
Docker will automatically pull the images from your Docker Hub and start all the services. You can then access the dashboard at http://localhost:3000.

Note: If you are accessing the dashboard from outside the Kali machine (e.g., from your phone or another PC), change PUBLIC_IP=localhost in the .env file to the actual IP address of your Kali machine.