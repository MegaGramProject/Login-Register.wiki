* When using Google Cloud OAuth to sign in with Google, a secure, passwordless account is created.

* <b>Specifically</b>, I will be using <b>Google Cloud OAuth</b> to enable users to both <b>create accounts and login to them</b> using their <b>Google email-addresses</b>.

* Below are the <b>steps</b> I would take to <b>use it effectively</b> in my project.

    1. Go to Google Cloud <b>console</b>, go into the <b>Megagram project</b>(id: 'megagram-461821') if not already, and enter 'clients' in the search-bar. Click 'Clients' and then click 'Create client'.

    2. Enter the <b>following details</b> to create the client:
        Application type -> <b>Web application</b>,
        Name -> <b>Megagram</b>, 
        Authorized JavaScript origins -> <b>[https://project-megagram.com]</b>

    3. The newly generated client will have an id and a secret. Let's assume the id is <b>242564945653-d5s957uogk2cqcgb4skejc2rcb2rbtcr</b>, and the secret is <b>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</b>. To enable it in the <b>Login.html</b>, add these to the <b>head-tag</b>:

    ```html
    <meta name="google-signin-client_id" content="242564945653-d5s957uogk2cqcgb4skejc2rcb2rbtcr.apps.googleusercontent.com">

    <script src="https://apis.google.com/js/platform.js" async defer></script>
    ```

    4. Add the following <b>Google sign-in buttons to Login.html</b>: 1 underneath the <b>'Log in' button</b> and one above the <b>Sign up link</b>:

     ```html
    <div class="g-signin2" data-onsuccess="onSigningUpWithGoogle"></div>
    <div class="g-signin2" data-onsuccess="onLoggingInWithGoogle"></div>
    ```

    5. Implement the <b>following methods</b> in the commented <b>JavaScript files</b>:

    ```js
    //Login.js
    async function onLoggingInWithGoogle(googleUser) {
        const googleIdToken = googleUser.getAuthResponse().id_token;
        const email = googleUser.getBasicProfile().getEmail();

       try {
            const response = await fetch('https://project-megagram.com/api/login_register_backend/loginUserWithGoogle',
            {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({
                    googleIdToken: googleIdToken
                })
            });
            
            if (response.status == 404) {
                loginErrorMessage.css('display', 'inline-block');
                loginErrorMessage.text('User not found');
            }

            else if (response.status == 403) {
                loginErrorMessage.css('display', 'inline-block');
                loginErrorMessage.text('The server could not validate your login with Google');
            }

            else if (response.status == 200) {
                const usernameOfLoggedInUser = await response.text();
                window.location.href = `https://project-megagram.com/${usernameOfLoggedInUser}`;
            }
        }
        catch {
            loginErrorMessage.css('display', 'inline-block');
            loginErrorMessage.text('There was trouble connecting to the server to validate your login with Google');
        }
    }


    //Login.js
    function onSigningUpWithGoogle(googleUser) {
        const googleIdToken = googleUser.getAuthResponse().id_token;
        const email = googleUser.getBasicProfile().getEmail();

        sessionStorage.setItem('googleIdToken', googleIdToken);
        sessionStorage.setItem('email', emailAddress);

        if (currLangCode === 'en') {
            window.location.href = 'https://project-megagram.com/login-register/register';
        }
        else {
            window.location.href = `https://project-megagram.com/login-register/register?language=
            ${langCodeToLongForm[currLangCode]}`;
        }       
    }

    /*
        Once the user is in the register page, the register page will realize that there is a googleIdToken in the 
        sessionStorage; hence, it will leave out the 'email' and 'password' input fields. All the user needs to enter
        is the username and full-name of their new Megagram account. Then, the user will click next and go to the age-check
        page. After passing that, since the AgeCheck website also realizes that there is a googleIdToken in the sessionStorage, it will skip the Confirm-Code step and instead directly call the method below:
    */


    //AgeCheck.js
    function createUserThatSignedUpViaGoogle() {
        errorMessage.css('display', 'none');
        nextButton.css('display', 'none');
        
        const createUserURL = 'https://project-megagram.com/api/login_register_backend/createUser';
        const userData = {
            username: sessionStorage.getItem('username'),
            fullName: sessionStorage.getItem('fullName'),
            password: sessionStorage.getItem('password'),
            dateOfBirth: getDateObjectFromDOBString(birthMonth.val() + birthDay.val() + birthYear.val()),
            contactInfo: sessionStorage.getItem('emailAddress'),
            googleIdToken: sessionStorage.getItem('googleIdToken')
        };

        const headers  = {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                credentials: 'include'
            },
            body: JSON.stringify(userData)
        };

        fetch(createUserURL, headers)
        .then(response => {
            if (!response.ok) {
                errorMessage.css('display', 'inline-block');
                errorMessage.text(
                    `The server had trouble creating your account. The provided confirmation-code may or may not be correct.`
                );
            }
            else {
                sessionStorage.clear();

                window.location.href = `https://project-megagram.com/${username}`;
            }
        })
        .catch(_ => {
            errorMessage.css('display', 'inline-block');
            errorMessage.text(
                `There was trouble connecting to the server to create your account. The provided confirmation-code may or may not be correct.`
            );
        });

        nextButton.css('display', '');
    }
    ```

    6. Implement the <b>following methods</b> in <b>login_register_backend</b> to authenticate the <b>googleIdToken</b>: (update fully after finished with backend modifications)

    ```py
    from google.oauth2 import id_token
    from google.auth.transport import requests

    def login_user():
        try:
            idinfo = id_token.verify_oauth2_token(token, requests.Request(), '242564945653-d5s957uogk2cqcgb4skejc2rcb2rbtcr')
            userid = idinfo['sub']
            email = idinfo['email']
        except ValueError:
            pass


    def create_user():
        try:
            idinfo = id_token.verify_oauth2_token(token, requests.Request(), '242564945653-d5s957uogk2cqcgb4skejc2rcb2rbtcr')
            userid = idinfo['sub']
            email = idinfo['email']
        except ValueError:
            pass

    ```

    7. In the <b>users database</b>, for any user that has <b>logged in via Google</b>, their email-address will be <b>set to their Google account's email-address</b>, and their <b>password and password_salt</b> will both be <b>set to null</b>.