There are many ways one could use DIDs and more specifically, Verifiable Credentials(VCs for short) and one of the most common use cases has to do with DID authentication mechanism. 

The following is an example of how a website could implement Sign Up and Login features whereby the users have total control over their DIDs. This provides a unique use case of a decentralized login mechanism. Note that there are many other ways to do this and this is just one way the DID auth could work:

![DID Auth using Identity Snap jpg](https://user-images.githubusercontent.com/2739378/215871666-5deebd12-8f7e-4704-bc14-5bdc5c1cdebe.jpg)

# How the Signup works
1. The user clicks on Sign Up button on the example website
2. The website interacts with the backend API server to generate a Verifiable Credential with some data within it(such as the user's name, username, etc. This can be any arbitrary data the Company A wants to put in the Verifiable Credential they issue using their DID private key)
3. The backend API server sends back the generated VC back to the example website
4. The website calls the "saveVC" API of Identity Snap to save this newly generated VC in the snap storage within Metamask

# How the Login works
5. The user clicks on Login button on the example website
6. The website calls the "getVCs" API of Identity Snap to retrieve all the VCs that are in the user's snap storage within Metamask
7. The website displays the list of user VCs from which the user needs to select which VC to use to login to the website
8. After the user chooses the VC to login with, the website calls the "createVP" API of Identity Snap to generate a Verifiable Presentation out of the VC the user chose. Developers may choose to add a "challenge" when calling this snap API for additional security.
9. The website sends the VP to the backend API server where a method to verify VP will be called to ensure the VP and VC are legitimate and signed by Company A's DID and that the VP does belong to the user
10. The backend API server sends a message to the website saying everything was verified successfully and log the user into the website

If you would like to see an example project implementing this exact DID auth mechanism, check out the following repos:
- Example Site that integrates with Identity Snap: 
    - Main repo: https://github.com/tuum-tech/identity-snap/tree/v0.5.0/packages/site
    - Login Page code: https://github.com/tuum-tech/identity-snap/blob/v0.5.0/packages/site/src/pages/login.tsx
    - Available on http://localhost:8000/login
- Example Backend API server that uses Veramo agent to issue verifiable credentials automatically: https://github.com/tuum-tech/identity-backend/tree/v0.5.0