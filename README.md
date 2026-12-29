
export default {
  async fetch(request, env) {
    const url = new URL(request.url);

    if (url.pathname === "/api/health") {
      return Response.json({
        status: "online",
        service: "AYMAN DNS",
        version: "1.0.0"
      });
    }

    return new Response(`<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>AYMAN DNS</title>
<style>
body{margin:0;background:#071326;color:white;font-family:Arial;text-align:center}
header{padding:25px;background:#10233f;color:#38baff;font-size:25px;font-weight:bold}
main{padding:90px 20px}
h1{font-size:40px}
span{color:#38baff}
p{color:#b5c5d9;line-height:1.8}
a{display:inline-block;background:#168eea;color:white;padding:14px 25px;border-radius:8px;text-decoration:none;margin-top:20px}
footer{padding:25px;color:#9eb0c8}
</style>
</head>
<body>
<header>AYMAN DNS</header>
<main>
<h1>Your DNS. <span>Your Network.</span></h1>
<p>Secure, fast and reliable Private DNS Management Platform.</p>
<a href="mailto:support@aymanbd.xyz">Contact Support</a>
</main>
<footer>© 2026 AYMAN DNS. All Rights Reserved.</footer>
</body>
</html>`, {
      headers: {
        "Content-Type": "text/html;charset=UTF-8"
      }
    });
  }
};
