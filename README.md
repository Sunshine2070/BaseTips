# BaseTips
BaseTip Protocol is a simple Web3 smart contract project that allows users to support creators by sending on-chain tips and messages on the Base network.
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/*
    BaseCreatorTip
    A simple smart contract for tipping creators on the Base network
*/

contract BaseCreatorTip {

    address public owner;
    uint256 public totalTips;

    struct Tip {
        address from;
        uint256 amount;
        string message;
        uint256 timestamp;
    }

    Tip[] public tips;

    event NewTip(address indexed from, uint256 amount, string message);

    constructor() {
        owner = msg.sender;
    }

    function sendTip(string memory _message) public payable {
        require(msg.value > 0, "Tip must be greater than 0");

        tips.push(
            Tip(msg.sender, msg.value, _message, block.timestamp)
        );

        totalTips += msg.value;

        emit NewTip(msg.sender, msg.value, _message);
    }

    function getAllTips() public view returns (Tip[] memory) {
        return tips;
    }

    function withdrawTips() public {
        require(msg.sender == owner, "Not contract owner");

        payable(owner).transfer(address(this).balance);
    }
}
