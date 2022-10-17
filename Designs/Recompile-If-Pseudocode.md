```
// shared_object is compiled from sources
// recompile if was_modified -> true
procedure was_modified
|   for each source_file in sources
|   |   if source_file.last_modified > shared_object.last_modified
|   |   |   return true
|   |   end if
|   end for
|   return false
end procedure
```