# SimpleWhitelist.sol
Contract deployed via Web3 SimpleWhitelist.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleWhitelist {
    mapping(address => bool) public whitelist;

    function add(address _user) public {
        whitelist[_user] = true;
    }

    function isWhitelisted(address _user) public view returns (bool) {
        return whitelist[_user];
    }
}
