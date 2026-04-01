# Time-weighted-voting-voting-power-grows-with-holding-time-
Time‑weighted voting (voting power grows with holding time)
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract TimeVote {
    mapping(address => uint256) public joined;
    uint256 public yes;
    uint256 public no;

    function join() public {
        if (joined[msg.sender] == 0) joined[msg.sender] = block.timestamp;
    }

    function vote(bool v) public {
        require(joined[msg.sender] > 0, "Not joined");
        uint256 weight = block.timestamp - joined[msg.sender];
        if (v) yes += weight;
        else no += weight;
    }
}
