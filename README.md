# Multi-Facet-Diamond-Proxy-EIP-2535-Basic-
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/access/Ownable.sol";

contract Diamond is Ownable {
    struct Facet {
        address facetAddress;
        bytes4[] functionSelectors;
    }

    mapping(bytes4 => address) public facetAddress;
    Facet[] public facets;

    constructor(address initialOwner) Ownable(initialOwner) {}

    function addFacet(address _facet, bytes4[] memory _selectors) external onlyOwner {
        for (uint i = 0; i < _selectors.length; i++) {
            facetAddress[_selectors[i]] = _facet;
        }
        facets.push(Facet(_facet, _selectors));
    }

    fallback() external payable {
        address facet = facetAddress[msg.sig];
        require(facet != address(0), "Function not found");
        assembly {
            calldatacopy(0, 0, calldatasize())
            let result := delegatecall(gas(), facet, 0, calldatasize(), 0, 0)
            returndatacopy(0, 0, returndatasize())
            switch result
            case 0 { revert(0, returndatasize()) }
            default { return(0, returndatasize()) }
        }
    }
}
