Den Refreshtoken brauchst du, um einen neuen Accesstoken ohne erneute Login-aufforderung zu erstellen. Den Token kriegst du bei einem Login.

`$info_request = "https://oauth.the-systems.eu/token.php";`
`$info = curl_init();`
			
`curl_setopt_array($info, array(`
	`CURLOPT_URL => $info_request,`
	`CURLOPT_CUSTOMREQUEST => "POST",`
	`CURLOPT_POSTFIELDS => "client_id=".$client_id."&client_secret=".$client_secret."&grant_type=refresh_token&refresh_token=".$_SESSION['refresh_token'],`
	`CURLOPT_HTTPHEADER => array(`
		`"cache-control: no-cache",`
		`"content-type: application/x-www-form-urlencoded"`
	`),`
`));`
`curl_setopt($info, CURLOPT_RETURNTRANSFER, true);`
`$resp = json_decode(curl_exec($info));`
`curl_close($info);`