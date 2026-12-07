# Pickle RCE A-proof-of-concept
The Flask app allows importing base64-encoded state files via /import, which it deserializes using pickle.loads() directly on user input — opening the door to arbitrary code execution if an attacker crafts a malicious payload and here we craft one for enviroments we have permission to test on
