## -Auth Analyzer and EAP Forced Reauthentication Attack

Silentbridge can automatically detect the type of EAP method used by the target supplicant using either of the following flags:

- **--auth-analyzer-active** -- Uses EAP Forced Reauthentication Attack for faster results. Automatically captures usernames and password hashes for supplicants that use EAP-MD5. Intended for use with Device Configuration A.
- **--auth-analyzer-passive** -- Slower, purely passive analysis. Intended for use with Device Configuration B.



The --auth-analyzer-active and --auth-analyzer-passive flags can be used to determine the authentication type used by the supplicant. The --auth-analyzer-active flag is intended to be used with LATERLINKDevice Configuration A. The --auth-analyzer-passive flag is intended to be used with LATERDEVICECONFIGURATIONB.



Once you've setup the transparent bridge as described in SECTION, you can proceed to determining the authentication type used by the supplicant.  You can do this by running silentbridge with the auth-analyzer flag as shown below:

	./silentbridge --analyze-auth --client-mac SUPPLICANT_MAC_ADDRESS --upstream UPSTREAM_IFACE

Silentbridge will send spoofed EAPOL-Start frames to the authenticator as if they came from the supplicant. This tricks the authenticator into forcing the supplicant to reauthenticate. As the supplicant reauthenticates, silentbridge analyzes the reauthentication attempt to determine the authentication type in use (shoutout to REFERENCE for the  original analysis logic). 

INSERT GIF HERE

 If EAP-MD5 is in use, silentbridge will capture the MD5 hash and display it to the user. 

INSERT GIF HERE