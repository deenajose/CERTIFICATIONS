mkdir certifications
cd certifications

# copy your PDFs in here

git init
git add .
git commit -m "Add certifications"
git branch -M main
git remote add origin https://github.com/deenajose/certifications.git
git push -u origin main
