This will create and encrypt a [deploy key](https://blog.github.com/2015-06-16-read-only-deploy-keys/) for Travis CI.  
The deploy key is used to let Travis CI have read and write access to the repository it's assigned to.

#### 1. Generate key

    ssh-keygen -t rsa -b 4096 -C "<email_address>" -f deploy -N ''

Copy the contents of `deploy.pub` and use it to add a new deploy key on GitHub for the project.  
This deploy key **will need read access!**

Remember to **delete the `deploy.pub` file** so it doesn't accidentally get committed.

#### 2. Authenticate with Travis

    travis login

This requires the [Travis CI Gem](https://github.com/travis-ci/travis.rb) installed on the system.

#### 3. Encrypt the private key

    travis encrypt-file deploy

This will encrypt the private key to a file `deploy.enc`, and it'll upload the decryption keys to the repository on the Travis CI website for you. This is the reason why we had to log in earlier.  
Notice the `openssl` instructions written to the screen, you'll need to add these to your `.travis.yml` file.

Remember to **delete the `deploy` file** so it doesn't accidentally get committed.

#### 4. Encrypt git config variables

    travis encrypt GIT_EMAIL="<email_address>" GIT_NAME="<user_name>"

Copy the output secret from this to your `.travis.yml` file.

### Example `.travis.yml` file

Here's an example where I've used a python script that pushes updates to the repository's wiki upon master pushes.  
The entirety of `before_script` is to decrypt and add the deploy key we added, which is the relevant part here.

I've also moved my `deploy.enc` file to a subdir `.travis` to keep my repository clean.

```yaml
language: python

python:
  - "3.6"

branches:
  only:
    - master

before_script:
  - openssl aes-256-cbc -K $encrypted_..._key -iv $encrypted_..._iv -in .travis/deploy.enc -out "$HOME/.ssh/deploy" -d
  - chmod 600 "$HOME/.ssh/deploy"
  - echo -e "Host github.com\n\tIdentityFile $HOME/.ssh/deploy\n" >> $HOME/.ssh/config
  - git config --global user.email "$GIT_EMAIL"
  - git config --global user.name "$GIT_NAME"

script:
  - git clone "git@github.com:$TRAVIS_REPO_SLUG.wiki" .wiki
  - python3 .travis/wiki.py
  - cd .wiki
  - git add .
  - git commit -m "$TRAVIS_COMMIT"
  - git push origin master

env:
  global:
    - secure: kEJoP...
    - secure: 9J6WY...

```