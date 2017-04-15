> Before a command can be executed, it first needs to be [declared](https://github.com/MickeyUK/gm-developer-console/wiki/Declaring-Commands) in the create event for **obj_console**.

Commands are executed in the **User Defined 0** event for **obj_console**. The submitted command string is stored in the variable **command**, and submitted arguments are stored in the **arg** array.

The easiest way to handle executing commands is with the switch statement, like this:

    switch(command) {
        case "score":
                score = arg[0];
            break;
        case "create_powerup":
                instance_create(arg[0],arg[1],obj_powerup);
            break;
    }


