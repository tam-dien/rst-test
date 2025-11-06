.. file-id: 15312
.. generated: 2025-11-06T03:45:03.724323Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 120px
.. figure:: /images/fig_86.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.

.. separator: 7

.. code-block:: bash

    echo hello
.. code-block:: json

    { "k": "v" }

.. separator: 10

.. figure:: /images/fig_64.png
    :align: center
    :width: 50%

    Caption with :code:`inline`.

.. separator: 5

.. code-block:: yaml

    key: value
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: text

    console.log("hello")
.. code-block:: yaml

    key: value
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_2.png
    :alt: icon
    :align: left
    :width: 50%

.. separator: 6

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 5

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 2

.. image:: /images/example_8.png
    :alt: icon
    :align: right
    :width: 120px
.. admonition:: Important

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.

.. separator: 1

.. image:: /images/example_5.png
    :alt: example
    :align: right
    :width: 75%
.. image:: /images/example_2.png
    :alt: example
    :align: center
    :width: 480px
.. code-block:: bash

    echo hello

.. separator: 7

.. code-block:: bash

    echo hello
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: bash

    echo hello
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_4.png
    :alt: icon
    :align: center
    :width: 480px
.. code-block:: python
print('no indent under code-block')
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_9.png
    :alt: figure
    :align: center
    :width: 480px
.. figure:: /images/fig_30.png
    :align: right
    :width: 75%

    Caption with :code:`inline`.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. no_such::
    option1: value
   bad_indent_option: oops
