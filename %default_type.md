# The `%default_type` directive

The `%default_type` directive specifies the default `%type` for non-terminals.

    %default_type { MyTree * }

vs

    %type nt1 { MyTree * }
    %type nt2 { MyTree * }
    %type nt3 { MyTree * }
    ...
