# Vault with Shareholder Dillution

A vault can have a "protocol fee" which is paid to a DAO.

One way to implement this is to have the users of the protocol (borrowers, swappers, etc) pay an extra fee when they borrow or swap. But this would lead to gas overhead.

Instead, a protocol fee can charge LPs a percentage of the profits.

We consider "profit" to be the assets gained between calls to `deposit()` and `withdraw()`. We want to mint enough shares so that the dao gets 10% of that difference.

1. Derive the formula for `_mintProtocolFee()`. Let profit = currentAsset - lastAsset. Consider that the following ratio must hold:

mintAmount / (0.1 * profit) = currentShareSupply / (lastAsset + 0.9*profit)

This is another way of saying "the amount that gets minted can redeem 10% of the profit, and the previous supply can redeem all of the assets before profit plus 90% of the profits."

Transform the above equation into the one in the code.

2. Compare the equation to the one in Uniswap V2. https://github.com/Uniswap/v2-core/blob/ee547b17853e71ed4e0101ccfd52e70d5acded58/contracts/UniswapV2Pair.sol#L89 What similarities do you see? What is Uniswap V2's protocol fee?

3. Why is _mintProtocolFeeWrong() wrong? What wrong assumption does it make?

4. What would happen if we move `_mintProtocolFee()` to line 57 and 74 in our codebase respectively?

5. How would you modify `_mintProtocolFee()` so that it decreases linearly from 10% to 0% (and stays at 0%) after 1 year?