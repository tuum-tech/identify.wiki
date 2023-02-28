Since Identity Snap lives within Metamask itself, users won't be able to directly interact with the Snap so it has to be integrated on a website first and users interact with the snap through the website UI. As such, the first step is to integrate the Identity Snap and this article talks about how developers can do that along with integrating a simple "Hello World" feature of the Snap.

We have built an example website that does exactly this at https://github.com/tuum-tech/identity-snap/tree/v0.5.0/packages/site so feel free to check it out for more details.

# Add @tuum-tech/identity-snap to package.json
```npm install @tuum-tech/identity-snap@0.5.0```
or 
```yarn add @tuum-tech/identity-snap@0.5.0```

# Add the install flask button on your website(OPTIONAL)
Note that you can choose to do this for the users to make it easier for users to automatically install Metamask Flask but it's entirely up to you how you want to handle this. This is totally optional but we still recommend this for a great user experience.
```
const app = () => {
  const [state, dispatch] = useContext(MetaMaskContext);
         
  return (
    <Container>
      ....
        {!state.isFlask && (
          <Card
            content={{
              title: 'Install',
              description:
                'Snaps is pre-release software only available in MetaMask Flask, a canary distribution for developers with access to upcoming features.',
              button: <InstallFlaskButton />,
            }}
            fullWidth
          />
        )}
    ...
  )
}
```
* Check out code snippet for [MetamaskContext](https://github.com/tuum-tech/identity-snap/blob/v0.5.0/packages/site/src/hooks/MetamaskContext.tsx) to learn about how to interact with Metamask state.
* Check out code snippet for [SnapUtils](https://github.com/tuum-tech/identity-snap/blob/v0.5.0/packages/site/src/utils/snap.ts) to learn about how to interact with the Identity Snap from your website.
* Check out code snippet for the [main page](https://github.com/tuum-tech/identity-snap/blob/v0.5.0/packages/site/src/pages/index.tsx) to look at how to enable the installation of Metamask Flask and the Identity Snap.

# Add the Connect to Identity Snap button on your website
Note that before users can interact with the Identity Snap, it needs to first be installed on the Metamask itself so you can have a button on your website that lets users do exactly this.
```
const app = () => {
  const [state, dispatch] = useContext(MetaMaskContext);

  const handleConnectClick = async () => {
    try {
      await connectSnap();
      const installedSnap = await getSnap();

      dispatch({
        type: MetamaskActions.SetInstalled,
        payload: installedSnap,
      });
    } catch (e) {
      console.error(e);
      dispatch({ type: MetamaskActions.SetError, payload: e });
    }
  };
         
  return (
    <Container>
      ....
        {!state.installedSnap && (
          <Card
            content={{
              title: 'Connect to Metamask Snap',
              description:
                'Get started by connecting to and installing the Identity Snap.',
              button: (
                <ConnectButton
                  onClick={handleConnectClick}
                  disabled={!state.isFlask}
                />
              ),
            }}
            disabled={!state.isFlask}
          />
        )}
        {shouldDisplayReconnectButton(state.installedSnap) && (
          <Card
            content={{
              title: 'Reconnect to Metamask Snap',
              description:
                "While connected to a local running snap, this button will always be displayed in order to update the snap if a change is made. Note that you'll need to reconnect if you switch the network on Metamask at any point in time as that will cause your metamask state to change",
              button: (
                <ReconnectButton
                  onClick={handleConnectClick}
                  disabled={!state.installedSnap}
                />
              ),
            }}
            disabled={!state.installedSnap}
          />
        )}
    ...
  )
}
```

# Integrate with the "Hello World" API of the Identity Snap
We have a very simple snap API exposed that basically displays some message on Metamask confirmation box to demonstrate how a website can easily integrate with the Snap. You can check out all the Identity Snap APIs that you can integrate with at https://github.com/tuum-tech/identity-snap/blob/v0.5.0/packages/snap/src/index.ts

Let's see how we can interact with the "hello" API of the Identity Snap
```
export const sendHello = async () => {
  const defaultSnapOrigin = `npm:@tuum-tech/identity-snap`;
  await window.ethereum.request({
    method: `wallet_snap_${defaultSnapOrigin}`,
    params: {
      method: 'hello',
      params: {},
    },
  });
};
```
where `defaultSnapOrigin` can be one of the following:
1. `npm:@tuum-tech/identity-snap`: This is what you'll have most of the time if you are going to be integrating with the Identity Snap version that's on the npm registry.
2. `local:http://localhost:8080`: If you're running the Identity Snap locally on your development environment via [Identity Snap Local Environment](https://github.com/tuum-tech/identity-snap/tree/v0.5.0), the snap APIs are exposed on localhost:8080. Note that you would only use this if you're actively making some changes to the Identity Snap code locally otherwise, you'll be interacting with the Identity Snap npm package directly.

On the above `sendHello` method, we can see that it's invoking the `wallet_snap_*` method of Metamask. What this does is invoke the `hello` API of our Identity Snap. Identity Snap has implemented how to handle this API including what arguments to take(if any). Refer to https://github.com/tuum-tech/identity-snap/blob/v0.5.0/packages/snap/src/index.ts for more info on how this API is exposed via the Identity Snap. Also, refer to [Metamask Snap JSON-RPC API methods](https://docs.metamask.io/guide/snaps-rpc-api.html#table-of-contents) for more on how you can invoke other Metamask snap methods. 

Then, all we need to do now is to handle the `hello` snap API request on our frontend:
```
  const handleSendHelloClick = async () => {
    try {
      await sendHello();
    } catch (e) {
      console.error(e);
      dispatch({ type: MetamaskActions.SetError, payload: e });
    }
  };

  <Card
    content={{
      title: 'Send Hello message',
      description: 'Display a custom message within a confirmation screen in MetaMask.',
      button: (
        <SendHelloButton
          buttonText="Send message"
          onClick={handleSendHelloClick}
          disabled={!state.installedSnap}
        />
      ),
    }}
  />
```
Again, you can check out the full code at https://github.com/tuum-tech/identity-snap/blob/v0.5.0/packages/site/src/pages/index.tsx

# Integrate with other APIs exposed by Identity Snap
We have various examples on the example website where the website integrates with each and every APIs exposed by the Identity Snap such as:

** snap related APIs**
* `togglePopups`: Toggles the dialog box confirmation on Metamask(enable/disable)

**did related APIs**
* `getAvailableMethods`: Gets all the available did methods that can be used(eg. did:pkh, did:ethr, did:key, etc). We only support "did:pkh" method at the moment but we will be able to support multiple did methods in the future with Identity Snap such as "did:ethr", "did:key", "did:hedera" and much more.
* `getCurrentDIDMethod`: Get the current DID method to use. We only support "did:pkh" method at the moment but we will be able to support multiple did methods in the future with Identity Snap such as "did:ethr", "did:key", "did:hedera" and much more.
* `getDID`: Get the current DID of the user
* `resolveDID`: Resolve the DID and return a DID document
* `switchMethod.ts`: Switches the did method to use. We only support "did:pkh" method at the moment but we will be able to support multiple did methods in the future with Identity Snap such as "did:ethr", "did:key", "did:hedera" and much more.

** verifiable credential(vc) related APIs**
* `createVC`: Create a self-proclaimed Verifiable Credential using the user's private key. Note that often times, VCs for the users are generated on the backend server and passed back to the frontend to be stored on Metamask snap later
* `getSpecificVC`: Get a specific Verifiable Credential(stored on the snap) of the user by filtering through the query passed
* `getAllVCs`: Get all the Verifiable Credentials of the user that are stored on the snap
* `verifyVC`: Verify a Verifiable Credential. This checks whether the DID is a legitimate DID URL based on the did method specification and verifies whether the verifiable credential is also legitimate
* `removeVC`: Remove one or more VCs from the snap
* `deleteAllVCs`: Delete all the VCs from the snap
* `createVP`: Create a Verifiable Presentation(VP) from a Verifiable Credential(VC)
* `verifyVP`: Verify a Verifiable Presentation. This checks whether the DID is a legitimate DID URL based on the did method specification and verifies whether the verifiable presentation is also legitimate
* `syncGoogleVCs`: Syncs the Verifiable Credentials(VCs) between Metamask snap and Google drive account(if previously configured using `configureGoogleAccount` snap API)
* `getSupportedProofFormat`: Gets the supported proof formats within a Verifiable Credential(eg. jwt, lds, EthereumEip712Signature2021, etc)

** hedera related APIs**
* `connectHederaAccount`: Connect to a hedera account using ECDSA private key and hedera account Id(eg. 0.0.15140)
* `getHederaAccountId`: Retrieve a hedera account ID associated with the currently connected Metamask account

** google drive related APIs**
* `configureGoogleAccount`: Configure Google Account by saving the google access token which will be used to sync Verifiable Credentials(VCs) between Metamask snap and Google Drive using the `syncGoogleVCs` snap API

This is an ever-evolving list of APIs that are exposed via Identity Snap. In the future, we plan to support more sophisticated APIs related to various DID operations to make it easier for developers to integrate the snap capabilities onto their applications.



