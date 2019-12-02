# Absolute Imports jsconfig.json

```json
{
  "compilerOptions": {
    "baseUrl": "src"
  },
  "include": ["src"]
}
```

# setupTests.js

```js
import Enzyme from 'enzyme';
import Adapter from 'enzyme-adapter-react-16';

Enzyme.configure({ adapter: new Adapter() });
```

# wrapper

```jsx
let wrapper;

beforeEach(() => {
  wrapper = shallow(<Component />);
});
```

```jsx
let wrapper;

beforeEach(() => {
  const initialState = {
    comments: ['Comment 1', 'Comment 2']
  };

  wrapper = mount(
    <Store initialState={initialState}>
      <Component />
    </Store>
  );
});
```

```jsx
let wrapper;

beforeEach(() => {
  wrapper = mount(<Component />);
});

afterEach(() => {
  wrapper.unmount();
});
```

# Store

```jsx
import React from 'react';
import { Provider } from 'react-redux';
import { applyMiddleware, createStore } from 'redux';
import reduxThunk from 'redux-thunk';
import reducers from 'reducers';

export default ({ children, initialState = {} }) => {
  const store = createStore(
    reducers,
    initialState,
    applyMiddleware(reduxThunk)
  );
  return (
    <Provider store={store}>
      {children}
    </Provider>
  );
};
```

```jsx
ReactDom.render(
  <Store>
    <App />
  </Store>
  ,document.querySelector('#root')
);
```

# setup

```jsx
/**
 * Factory function to create a ShallowWrapper for the App component.
 * @function setup
 * @param {object} props - Component props specific to this setup.
 * @param {object} state - Initial state for this setup.
 * @returns {ShallowWrapper}
 */
const setup = (props={}, state=null) => {
  const wrapper = shallow(<Component {...props} />);
  return wrapper;
};
```

```jsx
const defaultProps = {};

/**
 * Factory function to create a ShallowWrapper for the App component.
 * @function setup
 * @param {object} props - Component props specific to this setup.
 * @param {object} state - Initial state for this setup.
 * @returns {ShallowWrapper}
 */
const setup = (props={}, state=null) => {
  const setupProps = {...defaultProps, ...props};
  const wrapper = shallow(<Component {...setupProps} />);
  if (state) wrapper.setState(state);
  return wrapper;
};
```

```jsx
import storeFactory from '/testUtils/storeFactory';

/**
 * Factory function to create a ShallowWrapper for the App component.
 * @function setup
 * @param {object} initialState - Initial state for this setup.
 * @returns {ShallowWrapper}
 */
const setup = (initialState={}) => {
  const store = storeFactory(initialState);
  const wrapper = shallow(<Component store={store} />);
  return wrapper;
};
```

# findByTestAttr

```js
/**
 * Return Wrapper containing node(s) with the given data-test attribute.
 * @param {Wrapper} wrapper - Enzyme wrapper to search within.
 * @param {string} val - Value of data-test attribute for search.
 * @returns {Wrapper}
 */
export default function findByTestAttr(wrapper, val) => {
  return wrapper.find(`[data-test="${val}"]`);
};
```

# checkProps

```js
import checkPropTypes from 'check-prop-types';

export default function(component, conformingProps) {
  const propError = checkPropTypes(
    component.propTypes,
    conformingProps,
    'prop',
    component.name
  );
  expect(propError).toBeUndefined();
};
```

# storeFactory

```js
import { createStore, applyMiddleware } from 'redux';
import rootReducer from 'reducers';
import { middleware } from 'configureStore';

/**
 * Create a testing store with imported reducers, middleware, and initial state.
 *  globals: rootReducer, middleware.
 * @function storeFactory
 * @param {object} initialState - Initial state for this store.
 * @returns {Store} - Redux store.
 */
export default function storeFactory(initialState) {
  const createStoreWithMiddleware = applyMiddleware(...middleware)(createStore);
  return createStoreWithMiddleware(rootReducer, initialState);
};
```

# configureStore.js

```js
import { createStore, applyMiddleware } from 'redux';
import ReduxThunk from 'redux-thunk';
import rootReducer from 'reducers';

export const middleware = [ReduxThunk];

const createStoreWithMiddleware = applyMiddleware(...middleware)(createStore);

export default createStoreWithMiddleware(rootReducer);
```

# moxios

```js
beforeEach(() => {
  moxios.install();
  moxios.stubRequest('http://jsonplaceholder.typicode.com/comments',{
    status: 200,
    response: [{ name: 'Fetch 1' }, { name: 'Fetch 2' }]
  });
});
```

```js
it('', (done) => {
  const wrapper = mount(
    <Store>
      <App />
    </Store>
  );
  moxios.wait(() => {
    wrapper.update();
    expect(wrapper.find('li').length)).toEqual(2);
    done();
    wrapper.unmount();
  });
});
```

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
const secretWord = 'party';
const store = storeFactory();

moxios.wait(() => {
  const request = moxios.requests.mostRecent();
  request.respondWith({
    status: 200,
    response: secretWord
  });
});

return store.dispatch(getSecretWord())
  .then(() => {
    const newState = store.getState();
    expect(newState.secretWord).toBe(secretWord);
  });
```

```js
export const getSecretWord = () => {
  return (dispatch) => {
    return axios.get('http://localhost::3030')
      .then((response) => {
        dispatch({
          type: actionTypes.SET_SECRET_WORD,
          payload: response.data
        });
      });
  };
};
```