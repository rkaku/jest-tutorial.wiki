# .at(index) => ShallowWrapper

```js
expect(wrapper.find(Foo).at(0).props().foo).toEqual('bar');
```

https://airbnb.io/enzyme/docs/api/ShallowWrapper/at.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/at.html

# .debug([options]) => String

```js
console.log(wrapper.debug());
console.log(wrapper.debug({ ignoreProps: true }));
console.log(wrapper.debug({ verbose: true }));
```
https://airbnb.io/enzyme/docs/api/ShallowWrapper/debug.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/debug.html

# .dive([options]) => ShallowWrapper

```js
const wrapper = shallow(<Input store={store} />).dive().dive();
console.log(wrapper.debug());
return wrapper;
```

```js
expect(wrapper.find(Bar).dive().find('.in-bar').length).toEqual(1);
```

https://airbnb.io/enzyme/docs/api/ShallowWrapper/dive.html

# .exists([selector]) => Boolean #fix

```js
expect(wrapper.exists('.foo-class')).toBe(true);
expect(wrapper.find('.bar-class').exists()).toBe(false);
```
https://airbnb.io/enzyme/docs/api/ShallowWrapper/exists.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/exists.html

# .find(selector) => ShallowWrapper
# .find(selector) => ReactWrapper

```js
expect(wrapper.find(CommentBox).length).toEqual(1); // .toHaveLength(number)
expect(wrapper.find('li').length).toEqual(2);
expect(wrapper.find('.foo').length).toEqual(1);
expect(wrapper.find('#bar').length).toEqual(1);
expect(wrapper.find('[htmlFor="checkbox"]').length).toEqual(1);
```

https://airbnb.io/enzyme/docs/api/ShallowWrapper/find.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/find.html

# .instance() => ReactComponent

```js
const successProp = wrapper.instance().props.success;

expect(successProp).toBe(success);
```

```js
const instance = wrapper.instance();

expect(instance).to.be.instanceOf(Stateful);
```

https://airbnb.io/enzyme/docs/api/ShallowWrapper/instance.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/instance.html

# .isEmptyRender() => Boolean

```js
expect(wrapper.isEmptyRender()).toEqual(true);
```

https://airbnb.io/enzyme/docs/api/ShallowWrapper/isEmptyRender.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/isEmptyRender.html

# .mount() => Self

```js
const wrapper = mount(<Foo id="foo" />);

wrapper.mount();
```

https://airbnb.io/enzyme/docs/api/ReactWrapper/mount.html

# .prop(key) => Any

```js
expect(wrapper.prop('includedProp')).toEqual('Success!');

const validInput = 1;
wrapper.find('ValidateNumberInputComponent').prop('onChangeHandler')(validInput);
expect(wrapper.state('number')).toEqual(number);

const invalidInput = 'invalid input';
wrapper.find('ValidateNumberInputComponent').prop('onChangeHandler')(invalidInput);
expect(wrapper.state('number')).toEqual(0);
```

```js
console.log(wrapper.prop('includedProp'));
// "Success!"

console.log(wrapper.prop('excludedProp'));
// undefined

console.log(wrapper.instance().props.excludedProp);
// "I'm not included"

console.log(wrapper.instance().props);
// React 16.* - Uncaught TypeError: Cannot read property 'props' of null
```

```js
wrapper.find('textarea').simulate('change', {
  target: {value: 'new comment'}
});
wrapper.update();
expect(wrapper.find('textarea').prop('value')).toEqual('new comment');
```

```js
wrapper.update();
wrapper.find('form').simulate('submit');
wrapper.update();
expect(wrapper.find('textarea').prop('value')).toEqual('');
```

```js
expect(wrapper.prop('foo')).toEqual(10);
```

https://airbnb.io/enzyme/docs/api/ShallowWrapper/prop.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/prop.html

# .render() => CheerioWrapper

```js
expect(wrapper.render().text()).toContain('Comment 1');
```

```js
const wrapper = shallow(<Bar />);
// const wrapper = mount(<Bar />);

expect(wrapper.find('.in-foo').length).toEqual(0);
expect(wrapper.find(Foo).render().find('.in-foo').length).toEqual(1);
```

https://airbnb.io/enzyme/docs/api/ShallowWrapper/render.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/render.html

# .setProps(nextProps[, callback]) => Self

```js
const wrapper = shallow(<Foo name="foo" />);
wrapper.setProps({ name: 'bar' });

expect(wrapper.find('.bar').length).toEqual(1);
```

https://airbnb.io/enzyme/docs/api/ShallowWrapper/setProps.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/setProps.html

# .setState(nextState[, callback]) => Self

```js
if (state) wrapper.setState(state);
return wrapper;
```

```js
wrapper.setState({ name: 'bar' });
```

https://airbnb.io/enzyme/docs/api/ShallowWrapper/setState.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/setState.html

# .simulate(event[, mock]) => Self

```js
wrapper.find('textarea').simulate('change', {
  target: {value: 'new comment'}
});
wrapper.find('form').simulate('submit');
wrapper.find('.fetch-comments').simulate('click');
```

https://airbnb.io/enzyme/docs/api/ShallowWrapper/simulate.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/simulate.html

# .state([key]) => Any

```js
const initialCounterState = wrapper.state('counter');

expect(initialCounterState).toEqual(0);
```

```js
expect(wrapper.state().foo).toEqual(10);
expect(wrapper.state('foo')).toEqual(10);
```

https://airbnb.io/enzyme/docs/api/ShallowWrapper/state.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/state.html

# .text() => String #fix

```js
expect(counterDisplay.text()).toContain(counter + 1);

expect(wrapper.text()).toEqual('foo');
```
https://airbnb.io/enzyme/docs/api/ShallowWrapper/text.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/text.html

# .unmount() => Self

```js
wrapper.unmount();
```

https://airbnb.io/enzyme/docs/api/ShallowWrapper/unmount.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/unmount.html

# .update() => Self

```js
wrapper.update();
```

https://airbnb.io/enzyme/docs/api/ShallowWrapper/update.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/update.html