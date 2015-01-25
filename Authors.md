<center><h1>hwmultd: A daemon to multicast hardware information, or respond to mutlicasted hardware information </h1></center>

<center><h3> Anthony G. Basile</h3></center></center>

<center><h3>Department of Information Technological, D’Youville College, Buffalo, New York 14201-1084</h3></center>

<center><h3>Abstract<h3></center>

hwmultd operates in one of two modes (or both).  As a server, hwmultd monitors hardware information and multicasts it so that other computers in the same multicast group can act accordingly.  As a client, hwmultd listens to multicasted hardware information and acts accordingly.  For example, one box (the server) can multicast entropy while others listening (the clients) can add it to their own entropy pools.