.. file-id: 259
.. generated: 2025-11-06T03:45:01.077498Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_92.png
    :align: right
    :width: 75%

    Demo figure.
.. figure:: /images/fig_48.png
    :align: left
    :width: 240px

    Test only.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 50%
.. code-block:: toml

    a = 1
b = 2
.. code-block:: python
print('no indent under code-block')

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 3

.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_69.png
    :align: left
    :width: 50%

    Caption with *emphasis*.
.. figure:: /images/fig_28.png
    :align: right
    :width: 75%

    Sample caption.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_7.png
    :alt: icon
    :align: right
    :width: 240px
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_4.png
    :alt: diagram
    :align: center
    :width: 75%
.. image:: /images/example_9.png
    :alt: icon
    :align: left
    :width: 50%

.. separator: 1

.. figure:: /images/fig_59.png
    :align: center
    :width: 75%

    Caption with *emphasis*.
.. code-block:: python
print('no indent under code-block')
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: json

    { "k": "v" }
.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 8

.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_88.png
    :align: right
    :width: 50%

    Test only.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 7

.. figure:: /images/fig_85.png
    :align: right
    :width: 75%

    Performance case.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 8

.. figure:: /images/fig_18.png
    :align: left
    :width: 50%

    Test only.

.. separator: 4

.. no_such::
    option1: value
   bad_indent_option: oops
