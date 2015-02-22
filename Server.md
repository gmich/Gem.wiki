## Server Setup
##Start a server
        
            var server = new Server { Name = "MyServer", 
                                      Port = 14242,
                                      DebugListener = Console.Write };

            server.RunAsync();

##Register a command

            NetworkConfig["Default"]
                         .RegisterCommand(command:"echo",description:"Display Messages",
                          callback:(host,command,args) 
                                 => host.SendToAll(args[0]));
  