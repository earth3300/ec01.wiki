Bright colors can be excluded manually by the following:

```$exclude = [ 
    'hue' => [ 'min' => 50, 'max' => 135 ],
    'sat' => [ 'min' => 75, 'max' => 75 ],
   ]; //bright yellow, bright green, bright blue.
```
and 

```if (
    $this->opts['exclude']
    && ( $hue >= $exclude['hue']['min'] && $hue <= $exclude['hue']['max'] )
    && ( $sat >= $exclude['sat']['min'] && $sat <= $exclude['sat']['max'] )
)
{
    continue;
}
```
In addition, the color palette can be restricted to a certain range by limiting the hues. For example, for a more earthy, natural look, the hues can be restricted to up to 220 degrees. hsl(220d, 25%, 25%) is a muted blue. Any hues higher than this are tending to the violet.  

The greens with a saturation of 25% are acceptable (for the purposes in mind), but a 50% saturation is too bright.