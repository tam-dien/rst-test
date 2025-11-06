.. file-id: 15013
.. generated: 2025-11-06T03:45:03.669113Z

Directive Stress Suite
======================

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python

    print('hello')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 9

.. note::

    Duis sagittis ipsum. Praesent mauris.

.. separator: 1

.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 9

.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python

    print('hello')

.. separator: 4

.. figure:: /images/fig_84.png
    :align: left
    :width: 75%

    Performance case.
.. image:: /images/example_7.png
    :alt: diagram
    :align: center
    :width: 240px
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: toml

    a = 1
b = 2
.. code-block:: python
print('no indent under code-block')
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python

    print('hello')
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
.. image:: /images/example_3.png
    :alt: example
    :align: center
    :width: 50%
.. code-block:: python
print('no indent under code-block')

.. separator: 10

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 6

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 1

.. image:: /images/example_9.png
    :alt: example
    :align: left
    :width: 240px

.. separator: 5

.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_4.png
    :alt: example
    :align: center
    :width: 50%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: bash

    echo hello
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_8.png
    :alt: figure
    :align: center
    :width: 480px
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
