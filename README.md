# Very-Basic-NFT-Mint
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SingleNFT {
    address public owner;
    string public tokenURI = "ipfs://Qm...your-metadata-here";
    bool public minted;

    constructor() {
        owner = msg.sender;
    }

    function mint() external payable {
        require(!minted, "Already minted");
        require(msg.value >= 0.005 ether, "Send at least 0.005 ETH");
        minted = true;
        owner = msg.sender;
    }

    function withdraw() external {
        require(msg.sender == owner, "Only owner");
        payable(owner).transfer(address(this).balance);
    }
}
