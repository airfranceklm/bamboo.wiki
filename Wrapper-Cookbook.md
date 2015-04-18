Assuming you have already installed chefdk and knife supermarket 

````
mkdir bp_bamboo/
git init
echo "Wrapper around supermarket Bamboo recipe" > README.md
git add README.md 
git commit
knife supermarket install bamboo
chef generate attribute
````