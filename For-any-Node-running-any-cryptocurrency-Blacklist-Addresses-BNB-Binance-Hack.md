So the FBI seeks a way for node operators to blocklist / blacklist addresses related to hacks like the Binance Hack where over $6 billion dollars was stolen and FTX etc. https://www.fbi.gov/investigate/cyber/alerts/2026/north-korea-responsible-for-6-billion-binance-attack

`"How you can help - FBI, USSS, and IRS-CI are urging private sector entities including THORNode operators, RPC node operators"`

Using this script you can run this script infront of your Node so even if you are a Node that does not support blacklisting you can still blacklist addresses using this script for example Thorchain rune, Zano ZEL, XMR Monero, ETH Ethereum etc.

To setup this script check this - https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/wiki/How-to-setup-this-script-to-protect-a-Node-crypto-currency

Then you can use the following to blacklist addresses of wallets related to hacking activities as requested by the FBI, CIA, MI5 and MI6 etc.

```lua
if not config_store.WAF_POST_Request_table then
config_store.WAF_POST_Request_table = {
	{
		"^0x8532FA14ACAf483729C449b8458aedDb900543D4$", --match data in requests with value blacklisted address
		".*", --matching any
	},
	{
		"^0xc887aF690E0301CD4edBbCe8F8d31b4EC65B286A$", --match data in requests with value blacklisted address
		"^.*$", --regex or exact match
	},
}
end
localized.WAF_POST_Request_table = config_store.WAF_POST_Request_table
```

Now no node operator has any excuse for not being able to blacklist or block these addresses since running nginx as a proxy infront of your node for protection and control allows you to prevent this type of activity and not be a part of it.
