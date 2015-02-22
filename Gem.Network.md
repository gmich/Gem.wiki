Gem.Network is a standalone library for creating client - server applications in .NET.

Using the fluent API or annotations you can create server - client events with ease.

## Package Types

        enum MessageType
        {
             Hail,
    
             ConnectionApproval,

             NewClient,
                
             Disconnect,

             Discovery,

             Data
         }

## Client

The client is the base class for sending or handling network incoming / outgoing messages. 

You can follow the  [[client setup guide|wiki/Client]] to set up a network event.
      

## Server Setup
        
            var server = new Server { Name = "MyServer", 
                                      Port = 14242,
                                      DebugListener = Console.Write };

            server.RunAsync();

            Thread.Sleep(1000);

            server.Stop();     