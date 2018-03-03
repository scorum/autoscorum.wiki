It can be raised in following cases:
1. Transaction signed with not the same chain_id as blockchain
2. Wrong operation id(operations sequence in graphenebase/operationids.py should be equal to sequence in operations vector in src/libraries/protocol/include/scorum/protocol/operations.hpp) 
3. You try to create_account with new name longer than 16 symbols