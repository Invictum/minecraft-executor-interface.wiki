**Javascript**
Use external crypto library
```
<script src="http://crypto-js.googlecode.com/svn/tags/3.0.2/build/rollups/hmac-sha256.js"></script>
<script src="http://crypto-js.googlecode.com/svn/tags/3.0.2/build/components/enc-base64-min.js"></script>

<script>
  var hash = CryptoJS.HmacSHA256("Body to sign", "securityToken");
  var hashInBase64 = CryptoJS.enc.Base64.stringify(hash);
  // For now signature value is placed inside hashInBase64 variable
</script>
```

**PHP**
```
$s = hash_hmac('sha256', 'Body to sign', 'securityToken', true);
echo base64_encode($s);
```

**Other languages**
Refer to original source available [here](https://www.jokecamp.com/blog/examples-of-creating-base64-hashes-using-hmac-sha256-in-different-languages)