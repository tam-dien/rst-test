.. file-id: 4122
.. generated: 2025-11-06T03:45:01.714464Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_5.png
    :alt: example
    :align: right
    :width: 50%

.. separator: 4

.. admonition:: Warning

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_24.png
    :align: left
    :width: 240px

    Performance case.
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_9.png
    :alt: figure
    :align: left
    :width: 120px
.. figure:: /images/fig_99.png
    :align: left
    :width: 50%

    Test only.

.. separator: 4

.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Curabitur sodales ligula in libero.

.. separator: 5

.. image:: /images/example_6.png
    :alt: example
    :align: center
    :width: 75%
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: yaml

    key: value
.. figure:: /images/fig_43.png
    :align: right
    :width: 50%

    Sample caption.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 2

.. figure:: /images/fig_61.png
    :align: right
    :width: 240px

    Performance case.
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 2

.. figure:: /images/fig_81.png
    :align: left
    :width: 480px

    Sample caption.

.. separator: 10

.. code-block:: python
print('no indent under code-block')
.. note::

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 3

.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 10

.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 6

.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
