# solidity6
Blockchain base
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@uniswap/v2-periphery/contracts/interfaces/IUniswapV2Router02.sol";
import "@openzeppelin/contracts/token/ERC20/IERC20.sol";

contract AddLiquidity {
    address public constant UNISWAP_V2_ROUTER = 0x7a250d5630B4cF539739dF2C5dAcb4c659F2488D; // Ethereum Mainnet
    // برای تست‌نت Sepolia یا شبکه‌های دیگر آدرس روتِر را تغییر دهید

    IUniswapV2Router02 public uniswapRouter;

    constructor() {
        uniswapRouter = IUniswapV2Router02(UNISWAP_V2_ROUTER);
    }

    /**
     * @dev اضافه کردن نقدینگی به جفت‌ارز TokenA/TokenB
     * @param tokenA آدرس توکن اول
     * @param tokenB آدرس توکن دوم (مثلاً WETH)
     * @param amountADesired مقدار دلخواه توکن A
     * @param amountBDesired مقدار دلخواه توکن B
     * @param amountAMin حداقل مقدار توکن A (برای جلوگیری از slippage)
     * @param amountBMin حداقل مقدار توکن B
     */
    function addLiquidity(
        address tokenA,
        address tokenB,
        uint256 amountADesired,
        uint256 amountBDesired,
        uint256 amountAMin,
        uint256 amountBMin
    ) external {
        // Approve روتر برای خرج کردن توکن‌ها
        IERC20(tokenA).transferFrom(msg.sender, address(this), amountADesired);
        IERC20(tokenB).transferFrom(msg.sender, address(this), amountBDesired);

        IERC20(tokenA).approve(address(uniswapRouter), amountADesired);
        IERC20(tokenB).approve(address(uniswapRouter), amountBDesired);

        // اضافه کردن نقدینگی
        uniswapRouter.addLiquidity(
            tokenA,
            tokenB,
            amountADesired,
            amountBDesired,
            amountAMin,
            amountBMin,
            msg.sender,           // دریافت‌کننده LP توکن
            block.timestamp + 300 // deadline (۵ دقیقه)
        );
    }

    // نسخه ETH (مثلاً برای جفت Token + ETH)
    function addLiquidityETH(
        address token,
        uint256 amountTokenDesired,
        uint256 amountTokenMin,
        uint256 amountETHMin
    ) external payable {
        IERC20(token).transferFrom(msg.sender, address(this), amountTokenDesired);
        IERC20(token).approve(address(uniswapRouter), amountTokenDesired);

        uniswapRouter.addLiquidityETH{value: msg.value}(
            token,
            amountTokenDesired,
            amountTokenMin,
            amountETHMin,
            msg.sender,
            block.timestamp + 300
        );
    }

    receive() external payable {}
}
