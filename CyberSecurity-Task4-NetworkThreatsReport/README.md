#Introduction
Network Security is a field of Cyber security that is used to protect the user's device form cyber threats and cyber crimes. It involves practices such as  detecting unauthorized access, security measures, acces to network etc. One of the most common network security practice is setting passwords. Network Security is important because we want to protect important data from leaking or going into wrong hands.


#Dos and Ddos
 A denial-of-service attack (DoS attack) is a cyberattack in which the perpetrator seeks to make a machine or network resource unavailable to its intended users by temporarily or indefinitely disrupting services of a host connected to a network. Denial of service is typically accomplished by flooding the targeted machine or resource with superfluous requests in an attempt to overload systems and prevent some or all legitimate requests from being fulfilled. The range of attacks varies widely, spanning from inundating a server with millions of requests to slow its performance or with a substantial amount of invalid data, to submitting requests with an illegitimate IP address, and launching "low and slow" attacks aimed at keeping connections open.

distributed denial-of-service attack (DdoS), the incoming traffic flooding the victim originates from many different sources. More sophisticated strategies are required to mitigate this type of attack; simply attempting to block a single source is insufficient. A DDoS attack is analogous to a group of people crowding the entry door of a shop, making it hard for legitimate customers to enter, thus disrupting trade and losing the business money. Criminal perpetrators of DDoS attacks often target sites or services hosted on high-profile web servers such as banks or credit card payment gateways. Revenge and blackmail, as well as hacktivism, can motivate these attacks.

Mitigation strategies:-identify human traffic with bot traffic
                               -After attack is detected activate filtering software
                               -use on premice or cloud based servers


#Man in the middle(MITM)
In this type of attack, the attacker seceretly eavesdropp on communication between two parties (possibally even change the content between the two parties). Here the attacker make the victim belive that they are communicating with each other, but in reality they are not.

Mitigation strategies:-strong encryption
                                -strict verification strategies
                                -secure network hygine


#IP spoofing
IP Spoofing involves sending requests to a server by using the IP address of some other computer. Here the attacker enters the network and observs the data exchange between the legitimate user and server. Then it uses the IP address of the user and sends some request to the server, pretending to be the user. The server thinks that it is the legitimate user and send the required data according to the source address. The source IP address is normally the address that the packet was sent from, but the sender's address in the header can be altered so that, to the recipient, it appears that the packet came from another source.

#Mitigation strategies:-use Firewalls
                                 -Packer filtering is one way to prevent 
                                 - Ingress filtering, standardized as BCP 38 is                                    performed at the gateway to a network  



#DNS Spoofing 
In DNS Spoofing the attacker corrupts the Domain Name Server(DNS) and sends the user some fake made up domain mostly in order to take data such as password, login id etc via phising. 

#Mitigation strategies:-Use DNSSEC (DNS Security Extensions
                                 -Use HTTPS
                                 -Keep DNS Software Updated

