- Check the Source IP address. Is the IP address 'internal' or 'external'?
- Check the reputation of the attacker's IP Address using the following resources.
- Is there a request from the Attacker IP address to the target server's SSH or RDP port?
- Does the Attacker IP address try to establish an SSH/RDP connection with multiple servers/clients as the target?
- Check the SSH/RDP audit logs to determine if the brute force attack was successful.  
	**For Windows:**  
	- Event ID 4624: An account was successfully logged on - Event ID 4625: An account failed to log on  
	**For Linux:**  
	- cat /var/log/auth.log | grep "Failed password" - cat /var/log/auth.log | grep "Accepted password"  
	A successful login after a series of failed logins from the same source address to the same target indicates that the brute force attack was successful.  
	Was the brute force attack successful?