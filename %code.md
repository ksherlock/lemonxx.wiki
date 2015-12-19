# The `%code` directive

The `%code` directive specifies a block of C code to be inserted at the end of the generated file.  Multiple `%code` blocks may be present.  See also, `%include`.

    %include {
      int main(int arg, char **argv) {
        void *p = ParseAlloc(malloc);
        ...
        ParseFree(p, free);
      }
    }


