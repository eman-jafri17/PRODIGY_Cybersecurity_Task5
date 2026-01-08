# PRODIGY_Cybersecurity_Task5
from scapy.all import sniff, IP

def packet_callback(packet):
    if IP in packet:
        print("Source IP:", packet[IP].src)
        print("Destination IP:", packet[IP].dst)
        print("Protocol:", packet[IP].proto)
        print("-" * 40)

sniff(prn=packet_callback, count=10)
