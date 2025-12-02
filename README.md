# base555556
Exploring Base Ecosystem Tokens Through Python  Many experimental tokens emerge on Base.
Python Example:
token_address = Web3.to_checksum_address("0x...")
abi = json.load(open("erc20.json"))

contract = w3.eth.contract(token_address, abi=abi)
print("Token name:", contract.functions.name().call())
print("Symbol:", contract.functions.symbol().call())
print("Supply:", contract.functions.totalSupply().call())
Useful for research and analytics.
