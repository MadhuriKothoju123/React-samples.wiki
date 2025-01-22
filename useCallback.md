``` java script

import React, { useCallback, useEffect, useRef } from 'react';
import './style.css';

export default function App() {
  const [count, setCount] = React.useState(0);
  const previousHandleClickRef = useRef();
  const handleClick = useCallback( value => {
    console.log('Clicked:', value);
  },[]);

    useEffect(() => {
    if (previousHandleClickRef.current) {
      console.log(
        'Are function references the same?',
        previousHandleClickRef.current === handleClick
      );
    }

    previousHandleClickRef.current = handleClick;
  }, [handleClick]);
  return (
    <div>
      <h1 style={{ color: 'white' }}>{count}</h1>
      <button type='button' onClick={() => setCount(count + 1)}>
        Increase count
      </button>
      <ChildComponent onItemClick={handleClick} />
    </div>
  );
}

const ChildComponent = React.memo(({ onItemClick }) => {

  const items = new Array(10).fill('Item');
  useEffect(() => {
    console.log('rendered child');
  }, []);
  return (
    <div>
      {items.map((item, index) => (
        <div
          style={{ color: 'white' }}
          key={index}
          onClick={() => onItemClick(item)}
        >
          {item}
        </div>
      ))}
    </div>
  );
});
```

