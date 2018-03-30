## Welcome to the Fix-NGINX-502-Bad-Gateway-Error wiki!

If you have configured NGINX as reverse/forward proxy and you're getting the following error:

## 502 Bad Gateway
## ----------------
## nginx (version)

## Troubleshooting:

1. Please check /var/log/nginx/error.log for more information.
2. Check the Security-Enhanced Linux (SELinux):
- Query the SELinux status: $ getenforce
- If in enforcing mode, disable SELinux: $ sudo setenforce 0
- Send your http/s request to the nginx and check if the error "502 Bad Gateway" is still showing.
3. Stop the Nginx service : $ sudo systemctl stop nginx

4. Configure SELinux:
   $ sudo yum install -y setroubleshoot-server selinux-policy-devel
   $ sudo sepolicy network -t http_port_t
   $ sudo semanage port -m -t http_port_t -p tcp 8080

5. Enable SELinux"
   $ sudo setenforce 1
   $ sudo systemctl restart nginx