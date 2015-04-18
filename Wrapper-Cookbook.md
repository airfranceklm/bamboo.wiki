Assuming you have already installed chefdk and knife supermarket 

````
mkdir company_bamboo/  # your wrapper
git init
echo "Wrapper around supermarket Bamboo recipe" > README.md
git add README.md 
git commit -m 'initial'
knife supermarket install bamboo
chef generate attribute
````