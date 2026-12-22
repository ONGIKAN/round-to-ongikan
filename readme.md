# round-to-ongikan

> ONGIKAN variant of [`sindresorhus/round-to`](https://github.com/sindresorhus/round-to) (MIT, baseline 8.0.1). Rounds a number to a specific number of decimal places, significant digits, or a nearest multiple, and maps rounding over arrays.

> [!NOTE]
> This is a downstream variant. Upstream code, copyright, and the upstream `license` file are preserved unchanged; see [`NOTICE`](./NOTICE) for the upstream URL, baseline commit, and license terms.

## Install

```sh
npm install round-to-ongikan
```

## Usage

```js
import {
	roundTo,
	roundToUp,
	roundToDown,
	roundToSignificant,
	roundToMultiple,
} from 'round-to-ongikan';

roundTo(1.234, 2);
//=> 1.23

roundToUp(1.234, 2);
//=> 1.24

roundToDown(1.234, 2);
//=> 1.23

roundToSignificant(1234.56, 2);
//=> 1200

roundToMultiple(13, 5);
//=> 15

roundTo([1.234, 5.678], 2);
//=> [1.23, 5.68]
```

Numbers are rounded to a specific number of fractional digits. Specifying a negative `precision` will round to any number of places to the left of the decimal.

```js
roundTo(1234.56, -2);
//=> 1200
```

Specifying an infinite `precision` will assume infinite decimal places.

```js
roundTo(0.1231782638, Infinity);
//=> 0.1231782638
```

## API

> [!NOTE]
> To suppress floating-point roundoff errors, the scaled value is normalized before rounding. Values extremely close to an integer or halfway boundary may be treated as lying exactly on that boundary. Consequently, rounding up or down does not guarantee an inequality relative to the original input.

### roundTo(number, precision, options?)

Round the decimals with [`Math.round`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/round) by default, after floating-point noise normalization.

If `number` is an array, every element is rounded with the same precision and options, and the resulting array is returned.

You can specify different rounding rules using the `roundingRule` option. The default behavior rounds away from zero for 0.5 cases (traditional rounding), but you can use banker's rounding, round up/down, or other rules.

```js
// Default behavior (away from zero)
roundTo(5.5, 0);
//=> 6
roundTo(-5.5, 0);
//=> -6

// Banker's rounding (to nearest even)
roundTo(5.5, 0, {roundingRule: 'toNearestOrEven'});
//=> 6
roundTo(4.5, 0, {roundingRule: 'toNearestOrEven'});
//=> 4

// Round up (toward +∞)
roundTo(5.2, 0, {roundingRule: 'up'});
//=> 6
roundTo(-5.2, 0, {roundingRule: 'up'});
//=> -5

// Map over an array
roundTo([1.234, 5.678], 2);
//=> [1.23, 5.68]
```

### roundToUp(number, precision)

Round up the decimals with [`Math.ceil`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/ceil), after floating-point noise normalization.

### roundToDown(number, precision)

Round down the decimals with [`Math.floor`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/floor), after floating-point noise normalization.

### roundToSignificant(number, digits, options?)

Round a number to a specific number of significant digits.

```js
roundToSignificant(1234.56, 2);
//=> 1200

roundToSignificant(0.001234, 2);
//=> 0.0012
```

- `digits` must be a positive integer.
- Non-finite values and `0` are returned unchanged.

### roundToMultiple(number, multiple, options?)

Round a number to the nearest multiple of `multiple`.

```js
roundToMultiple(12, 5);
//=> 10

roundToMultiple(13, 5);
//=> 15
```

- `multiple` must be a positive finite number.
- Non-finite `number` values are returned unchanged.

#### options

Type: `object`

##### roundingRule

Type: `'toNearestOrAwayFromZero' | 'toNearestOrEven' | 'up' | 'down' | 'towardZero' | 'awayFromZero'`\
Default: `'toNearestOrAwayFromZero'`

The rounding rule to use after floating-point noise normalization:

- `'toNearestOrAwayFromZero'` - Round to the closest value; if two values are equally close, the one with greater magnitude is chosen (traditional rounding).
- `'toNearestOrEven'` - Round to the closest value; if two values are equally close, the even one is chosen (banker's rounding).
- `'up'` - Round toward +∞.
- `'down'` - Round toward -∞.
- `'towardZero'` - Round toward zero (truncate).
- `'awayFromZero'` - Round away from zero.

## Test

```sh
npm test
```

Runs `xo` followed by `node --test`, the same test chain as upstream.

## License

MIT — see the upstream `license` file (preserved unchanged) and [`NOTICE`](./NOTICE). The variant's additions follow the upstream MIT license.
