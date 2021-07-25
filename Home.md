Welcome to the ChaserASEQuery wiki!

This is a very basic concept on how to query a Chaser server using the All Seeing Eye protocol. This is not how I use it in my apps, but a super simplified version so it can easily be interpreted how the data is managed.

This only requires sending a UDP packet to the server IP, port (+123), with the the char 's'. The response includes all server and player data and is parsed like the example in the Program.cs. I'm unconventional in my methods, including cleaning the response by adding a deliminator. None of this is necessary but just shown my preferred method of parsing server responses.