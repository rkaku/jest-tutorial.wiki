# setup

```jsx
/**
 * Factory function to create a ShallowWrapper for the App component.
 * @function setUp
 * @param {object} props - Component props specific to this setup.
 * @param {object} state - Initial state for this setup.
 * @returns {ShallowWrapper}
 */
const setUp = (props={}, state=null) => {
  const wrapper = shallow(<Component {...props} />);
  return wrapper;
};
```

```js
let wrapper;
beforeEach(() => {
  wrapper = setUp();
});
```

```jsx
let wrapper;
beforeEach(() => {
  const props = {
    header: 'Test Header',
    desc: 'Test Desc'
  };
  wrapper = setUp(props);
});
```

```jsx
const setUp = (initialState={}) => {
  const store = testStore(initialState);
  const wrapper = shallow(<App store={store} />);
  return wrapper;
};
```

```js
let wrapper;
beforeEach(() => {
  const initialState = {
    posts: [
      {
        title: 'Example title 1',
        body: 'Some text'
      }
    ]
  }
  wrapper = setUp(initialState);
});
```

# findByTestAttr

```js
/**
 * Return Wrapper containing node(s) with the given data-test attribute.
 * @param {ShallowWrapper} component - Enzyme wrapper to search within.
 * @param {string} attr - Value of data-test attribute for search.
 * @returns {ShallowWrapper}
 */
export default function findByTestAttr(component, attr) => {
  const wrapper = component.find(`[data-test="${attr}"]`);
  return wrapper;
};
```

# checkProps

```js
import checkPropTypes from 'check-prop-types';

/**
 * Return propError from comparison between propTypes and expectedProps.
 * @param {ShallowWrapper} component - Enzyme wrapper.
 * @param {object} expectedProps - Expected props.
 * @returns {object}
 */
export default function(component, expectedProps) {
  const propError = checkPropTypes(
    component.propTypes,
    expectedProps,
    'prop',
    component.name
  );
  return propError;
};
```

# Store

```js
import React from 'react';
import { Provider } from 'react-redux';
import { applyMiddleware, createStore } from 'redux';
// import reduxThunk from 'redux-thunk';
import { middleware } from 'createStore';
import rootReducer from 'reducers';

/**
 * Create Provider and a Store with imported reducers, middleware, and initial state.
 *   globals: reducers, middleware.
 * @function
 * @param {JSX} children - JSX Element
 * @param {object} initialState - Initial state for this store.
 * @returns {Store} - Provider with Redux store.
 */
export default ({ children, initialState }) => {
  const store = createStore(
    rootReducer,
    initialState,
    // applyMiddleware(reduxThunk)
    applyMiddleware(...middleware)
  );
  return (
    <Provider store={store}>
      {children}
    </Provider>
  );
};
```

# createStore

```js
import { applyMiddleware, createStore } from 'redux';
import reduxThunk from 'redux-thunk';
import rootReducer from 'reducers';

export const middleware = [reduxThunk];

export const createStoreWithMiddleware = applyMiddleware(...middleware)(createStore);

export const store = createStoreWithMiddleware(rootReducer);
```

# testStore

```js
import { applyMiddleware, createStore } from 'redux';
import { middleware } from 'createStore';
import rootReducer from 'reducers';

export default (initialState) => {
  const createStoreWithMiddleware = applyMiddleware(...middleware)(createStore);
  return createStoreWithMiddleware(rootReducer, initialState);
};
```

# moxios

```js
import moxios from 'moxios';

beforeEach(() => {
  moxios.install();
});

afterEach(() => {
  moxios.uninstall();
});
```

```js
const expectedState = [{title: 'Example title 1', body: 'Some text'}];
const store = testStore();

moxios.wait(() => {
  const request = moxios.requests.mostRecent();
  request.respondWith({
    status: 200,
    response: expectedState
  });
});

return store.dispatch(fetchPosts())
  .then(() => {
    const newState = store.getState();
    expect(newState.posts).toBe(expectedState);
  });
```

# mockFunc

```js
let wrapper;
let mockFunc;
beforeEach(() => {
  mockFunc = jest.fn();
  const props = {
    buttonText: 'Example Button Text',
    emitEvent: mockFunc
  };
  wrapper = shallow(<SharedButton {...props} />);
});
```

```js
it('Should emit callback on click event', () => {
  const button = findByTestAttr(wrapper, 'buttonComponent');
  button.simulate('click');
  expect(mockFunc.mock.calls.length).toBe(1);
});
```