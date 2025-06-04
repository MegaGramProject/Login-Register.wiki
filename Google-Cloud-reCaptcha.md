* reCAPTCHA is a <b>powerful bot blocker</b> that protects websites from <b>spam, abuse, and fraud</b>. It works by <b>analyzing user behavior</b> and other factors to <b>determine if an action</b> is being performed by a <b>human or a bot</b>.

* <b>Specifically</b>, I will be using the <b>invisible</b> reCaptcha to <b>frictionlessly prevent bots from logging in</b>.

* Below are the <b>steps</b> I would take to <b>use it effectively</b> in my project.

    1. Go to Google Cloud <b>console</b>, go into the <b>Megagram project</b>(id: 'megagram-461821') if not already, and enter 'reCaptcha' in the search-bar. Scroll down to <n>click '+ Create key'</b>.

    2. Enter the <b>following details</b> to create the key:
        Display-Name -> <b>Megagram-Login</b>,
        Application type -> <b>Web</b>,
        Domain-List -> <b>[project-megagram.com]</b>

    3. The newly generated reCaptcha <b>will have an ID</b>. Let's assume it is <b>6Ld7ylQrAAAAAEaMf9cY0eq2TKUveX4pp0m4x5KR</b>. To enable it in <b>Login.html</b>, add this to the <b>head-tag</b>:

    ```html
    <script src='https://www.google.com/recaptcha/enterprise.js?render=6Ld7ylQrAAAAAEaMf9cY0eq2TKUveX4pp0m4x5KR'></script>
    ```

    4. This will be the <b>updated loginUser function in Login.js</b>, which is called when <b>clicking the 'Log in' button</b>:
    ```js
    async function loginUser() {
        loginButton.off('click');

        const postOptions = {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            credentials: 'include'
        };

        if (isValidEmail(numberNameEmail.val()) || isValidNumber(numberNameEmail.val())) {
            postOptions.body = {
                contact_info: numberNameEmail.val(),
                password: password.val()
            };
        }
        else {
            postOptions.body = {
                username: numberNameEmail.val(),
                password: password.val()
            };
        }

        grecaptcha.enterprise.ready(async () => {
            const token = await grecaptcha.enterprise.execute('6Ld7ylQrAAAAAEaMf9cY0eq2TKUveX4pp0m4x5KR', {action: 'LOGIN'});
            postOptions.body.token = token
            postOptions.body = JSON.stringify(postOptions.body)
            
            try {
                const response = await fetch(`https://project-megagram.com/api/login_register_backend/loginUser`,
                postOptions)
                
                if (response.status == 404) {
                    loginErrorMessage.css('display', 'inline-block');
                    loginErrorMessage.text('User not found');
                }

                else if (response.status == 403) {
                    loginErrorMessage.css('display', 'inline-block');
                    loginErrorMessage.text("You're a bot and/or you entered the incorrect password");
                }

                else if (response.status == 200) {
                    const usernameOfLoggedInUser = await response.text();
                    window.location.href = `https://project-megagram.com/${usernameOfLoggedInUser}`;
                }
            }
            catch {
                loginErrorMessage.css('display', 'inline-block');
                loginErrorMessage.text('There was trouble connecting to the server to log you in');
            }

            loginButton.on('click', loginUser);
        });
    }
    ```

    5. This will be the <b>updated loginUser</b> endpoint function in <b>login_register_backend</b>. (update fully after finished with backend modifications)

    ```py
    from google.cloud import recaptchaenterprise_v1
    from google.cloud.recaptchaenterprise_v1 import Assessment


    def login_user(token):
        client = recaptchaenterprise_v1.RecaptchaEnterpriseServiceClient()

        event = recaptchaenterprise_v1.Event()
        event.site_key = 6Ld7ylQrAAAAAEaMf9cY0eq2TKUveX4pp0m4x5KR
        event.token = token

        assessment = recaptchaenterprise_v1.Assessment()
        assessment.event = event

        request = recaptchaenterprise_v1.CreateAssessmentRequest()
        request.assessment = assessment
        request.parent = 'projects/megagram-461821'

        response = client.create_assessment(request)

        if not response.token_properties.valid:
            print(
                'The CreateAssessment call failed because the token was '
                + 'invalid for the following reasons: '
                + str(response.token_properties.invalid_reason)
            )
            return

        if response.token_properties.action != 'LOGIN':
            print(
                'The action attribute in your reCAPTCHA tag does'
                + 'not match the action you are expecting to score'
            )
            return
        else:
            for reason in response.risk_analysis.reasons:
                print(reason)
            print(
                'The reCAPTCHA score for this token is: '
                + str(response.risk_analysis.score)
            )
        return response
    ```